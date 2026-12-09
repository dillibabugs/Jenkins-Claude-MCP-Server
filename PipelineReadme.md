# Jenkins Pipelines & Job Creation Guide

This `PipelineReadme.md` file contains two Jenkins Declarative Pipelines for `https://github.com/Sonal0409/mygithubactionsdemo.git`, job creation instructions, and steps for running Maven tests and archiving JAR artifacts.

---

## Pipeline 1: Conditional Build Pipeline (`pom.xml` Check)

```groovy
pipeline {
    agent any

    stages {
        stage('Get Code from GitHub') {
            steps {
                echo 'Stage 1: Cloning repository...'
                git branch: 'main', url: '[https://github.com/Sonal0409/mygithubactionsdemo.git](https://github.com/Sonal0409/mygithubactionsdemo.git)'
            }
        }

        stage('Build Code') {
            steps {
                echo 'Stage 2: Building code...'
                sh '''
                    if [ -f pom.xml ]; then
                        echo "pom.xml found, running Maven build..."
                        mvn package
                    else
                        echo "pom.xml is not available, listing workspace contents:"
                        ls -la
                    fi
                '''
            }
        }

        stage('Pipeline Status') {
            steps {
                echo 'Stage 3: All stages completed. Pipeline is running fine so far.'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS: CI-job-claude pipeline completed successfully!'
        }
        failure {
            echo 'BUILD FAILED: CI-job-claude pipeline failed. Please check the console logs.'
        }
        always {
            echo "Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
```

---

## Pipeline 2: Direct Build Pipeline (Runs `mvn package`)

```groovy
pipeline {
    agent any

    stages {
        stage('Get Code from GitHub') {
            steps {
                echo 'Stage 1: Cloning repository...'
                git branch: 'main', url: '[https://github.com/Sonal0409/mygithubactionsdemo.git](https://github.com/Sonal0409/mygithubactionsdemo.git)'
            }
        }

        stage('Build Code') {
            steps {
                echo 'Stage 2: Building code...'
                sh 'mvn package'
            }
        }

        stage('Pipeline Status') {
            steps {
                echo 'Stage 3: All stages completed. Pipeline is running fine so far.'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS: CI-job-claude pipeline completed successfully!'
        }
        failure {
            echo 'BUILD FAILED: CI-job-claude pipeline failed. Please check the console logs.'
        }
        always {
            echo "Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
```

---

## How to Create the Jobs in Jenkins

1. Open **Jenkins** and log in.
2. Click **New Item** on the left menu.
3. Enter a job name (for example, `pipeline-conditional-pom` or `pipeline-direct-maven`).
4. Select **Pipeline** and click **OK**.
5. Scroll down to the **Pipeline** section:
   - Set **Definition** to **Pipeline script**.
   - Paste **Pipeline 1** or **Pipeline 2** into the **Script** box.
6. Click **Save**.
7. Click **Build Now**, then open the build number (such as `#1`) -> **Console Output** to view the logs.

---

## Running Maven Tests and Archiving JAR Artifacts

Use `mvn test` to run unit tests and `archiveArtifacts` to save built JAR files from `target/*.jar`.

```groovy
pipeline {
    agent any

    stages {
        stage('Get Code from GitHub') {
            steps {
                echo 'Stage 1: Cloning repository...'
                git branch: 'main', url: '[https://github.com/Sonal0409/mygithubactionsdemo.git](https://github.com/Sonal0409/mygithubactionsdemo.git)'
            }
        }

        stage('Run Maven Tests') {
            steps {
                echo 'Stage 2: Running Maven unit tests...'
                sh 'mvn test'
            }
        }

        stage('Build & Archive JAR') {
            steps {
                echo 'Stage 3: Packaging application and archiving JAR artifacts...'
                sh 'mvn package'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true, allowEmptyArchive: true
            }
        }

        stage('Pipeline Status') {
            steps {
                echo 'Stage 4: All stages completed. Pipeline is running fine so far.'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS: CI-job-claude pipeline completed successfully!'
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
        }
        failure {
            echo 'BUILD FAILED: CI-job-claude pipeline failed. Please check the console logs.'
        }
        always {
            echo "Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
```

### Viewing Test Results and Downloading Archived JARs
1. Click **Build Now** and open the completed build (such as `#1`) under **Build History**.
2. Select **Test Result** to review unit test outcomes when XML reports exist.
3. Select **Build Artifacts** to download `.jar` files from `target/*.jar`.

