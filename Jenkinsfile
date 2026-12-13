pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Stage 1: Build: Compiling source code and packaging artifacts.'
                echo 'Tool: Apache Maven'
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2: Unit and Integration Tests: Verifying individual functions and component interactions.'
                echo 'Tools: JUnit (for unit testing) and REST Assured (for integration testing)'
            }
        }
        stage('Code Analysis') {
            steps {
                echo 'Stage 3: Code Analysis: Performing static code analysis for bugs, code style violations, and common java pitfalls.'
                echo 'Tool: SonarQube'
            }
        }
        stage('Security Scan') {
            steps {
                echo 'Stage 4: Security Scan: Scanning source code and dependencies for known vulnerabilities.'
                echo 'Tool: OWASP Dependency-Check'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5: Deploy to Staging: Deploying packaged build to the staging environment.'
                echo 'Tool: AWS EC2 instance'
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6: Integration Tests on Staging: Running end-to-end tests against the staging server.'
                echo 'Tool: Playwright'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Stage 7: Deploy to Production: Releasing the verified application to live production servers.'
                echo 'Tool: AWS EC2 instance'
            }
        }
    }
}
