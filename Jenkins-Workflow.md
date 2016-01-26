The Jenkins build job is a build pipeline created using the [Jenkins Workflow plugin](https://wiki.jenkins-ci.org/display/JENKINS/Workflow+Plugin). This plugin makes it possible to write a groovy script that exists out of a couple of stages in which test are executed, docker images are built and containers are started on acceptance and production environments. A nice overview of all features offered by the Jenkins Workflow plugin can be found [here](https://dzone.com/refcardz/continuous-delivery-with-jenkins-workflow). The most important part of the build pipeline is shown below. 

``` groovy
/* Jenkinsfile */

stage name: "commit"
    node("linux && docker") {
        cleanWorkspace()
        cloneProject()
        determineVersionNumber()
        setMvnVersion()
        buildCleanDbImage()
        buildMigratedDbImage()
        buildWithoutE2ETests()
        stopWhenFailures()
        stashWorkspace()
    }

stage name: "test"
    node("linux && docker") {
        unstashWorkspace()
        buildDockerImages()
        e2eTests()
        stopWhenFailures()
        tag()
    }

stage name: "pre-acc"
    input "Do you want to deploy to acc?"
    
stage concurrency: 1, name: "acc"
    node("linux && docker") {
        unstashWorkspace()
        stopAcc()   
        startAcc()
    }

stage name: "pre-prd"
    input "Do you want to deploy to prd?"

stage concurrency: 1, name: "prd"
    node("linux && docker") {       
        unstashWorkspace()
        stopPrd()
        startPrd()
    }

/********** Helper functions **********/
def buildWithoutE2ETests() {
    def dbName = "${COMMIT_DB_NAME}_${VERSION_NUMBER}"
    
    try {
        startContainer(DB_MIGRATED_IMAGE, dbName, JENKINS_NETWORK)
        mvn("clean install -Djenkins -Ddb.host=${dbName}:5432 
            -pl '!:dws-acc-tests'", MVN_FRONTEND_IMAGE, JENKINS_NETWORK)
    } catch(err) {
        printError(err)
        currentBuild.result  = "FAILURE"
    } finally {
        removeContainer(dbName)
        archiveAllTestResults()
        archiveArtifacts()
    }
}

def e2eTests() {
    def dbName = "${TEST_DB_NAME}_${VERSION_NUMBER}"
    def backendName = "${TEST_BACKEND_NAME}_${VERSION_NUMBER}"
    def frontendName = "${TEST_FRONTEND_NAME}_${VERSION_NUMBER}"

    try {
        startTestApplication(dbName, backendName, frontendName)
        mvn("clean install -Djenkins -DfrontendHost=${frontendName}:80 
            -DbackendHost=${backendName}:8080 -pl :dws-acc-tests",
            MVN_E2E_IMAGE, JENKINS_NETWORK)
    } catch(err) {
        printError(err)
        currentBuild.result  = "FAILURE"
    } finally {
        stopApplication(dbName, backendName, frontendName)
        archiveUiTestResults()
    }
}   

def mvn(task, mvnImageName, network) {
    def mvnName = "${JENKINS_MAVEN_NAME}_${VERSION_NUMBER}"

    try {
        startMvnContainer(mvnImageName, mvnName, network)
        execMvn(mvnName, task)  
    } catch(err) {
        printError(err)
        currentBuild.result  = "FAILURE"
    } finally {
        removeContainer(mvnName)
    }
}

/********** Basic Docker functions **********/
def startMvnContainer(mvnImageName, mvnContainerName, network) {
    def currentDir = pwd()
    killContainer(mvnContainerName)
    sh "docker run -t -d --name ${mvnContainerName} --net ${network} 
        -v $currentDir/dws:/usr/src/dws 
        -v /var/jenkins_home/.m2:/root/.m2 ${mvnImageName}"
}

def execMvn(mvnContainerName, task) {
    sh "docker exec ${mvnContainerName} mvn -B 
        -Dmaven.test.failure.ignore=true ${task}"
}
```

Creating the build job is as easy as just creating a new workflow job in Jenkins and configuring the location of the Jenkinsfile on GitHub.

``` bash
# workflow job configuration
Workflow 
    - Definition: Workflow script from SCM
        + SCM: Git
            * URL: https://github.com/cegeka/dev-workflow-skeleton.git
            * Credentials: none
            * Branches to build: */master
        + Script path: ops/jenkins/Jenkinsfile  
```
