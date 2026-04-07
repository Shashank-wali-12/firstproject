pipeline {
  agent any

  environment {
    // Update these values for your repository and target deployment
    APP_NAME = 'my-app'
    BUILD_DIR = 'target'
  }

  options {
    skipDefaultCheckout()
    timestamps()
    ansiColor('xterm')
    buildDiscarder(logRotator(numToKeepStr: '10', daysToKeepStr: '30'))
  }

  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM', branches: [[name: '*/main']],
          userRemoteConfigs: [[url: 'https://github.com/your-org/your-repo.git']]])
      }
    }

    stage('Prepare') {
      steps {
        script {
          echo "Preparing workspace for ${env.APP_NAME}"
          sh 'pwd'
          sh 'ls -la'
        }
      }
    }

    stage('Build') {
      steps {
        script {
          echo 'Building the application'
          // Replace the following command with your build tool: mvn, gradle, npm, etc.
          sh 'mvn clean package -DskipTests'
        }
      }
    }

    stage('Test') {
      steps {
        script {
          echo 'Running automated tests'
          // Replace with your project test command if not Maven
          sh 'mvn test'
        }
      }
    }

    stage('Archive Artifacts') {
      steps {
        archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
      }
    }

    stage('Deploy') {
      when {
        branch 'main'
      }
      steps {
        script {
          echo "Deploying ${env.APP_NAME} from ${env.BRANCH_NAME}"
          // Add your deployment commands here, such as shell scripts, kubectl, or terraform apply
          sh 'echo Deployment placeholder - replace with your actual deployment steps'
        }
      }
    }
  }

  post {
    always {
      junit '**/target/surefire-reports/*.xml'
      cleanWs()
    }
    success {
      echo 'Pipeline completed successfully.'
    }
    failure {
      echo 'Pipeline failed. Please check the build logs.'
    }
  }
}
