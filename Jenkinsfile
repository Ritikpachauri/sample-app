pipeline {
  agent any

  environment {
    MAVEN_OPTS = "-Dmaven.repo.local=${WORKSPACE}/.m2/repo"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Versioning') {
      steps {
        script {
          def count = sh(script: "git rev-list --count HEAD", returnStdout: true).trim()
          env.BUILD_VERSION = "0.1.${count}"
          echo "Using version: ${env.BUILD_VERSION}"
          sh "mvn -q -DskipTests=true versions:set -DnewVersion=${env.BUILD_VERSION} || true"
        }
      }
    }

    stage('Build') {
      steps {
        sh 'mvn -B clean package'
      }
    }

    stage('Archive') {
      steps {
        archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
      }
    }
  }
}
