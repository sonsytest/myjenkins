pipeline {
  agent any
  environment {
  PATH = "/opt/maven/bin:$PATH"
  }
  stages {
   stage ('git clone') {
     steps {
        git url: 'https://github.com/sonsytest/war-web-project-saidemy.git', branch: 'master'
     }
   }

   stage('build') {
     steps {
         sh 'mvn clean install'
     }
   }
  }
}
