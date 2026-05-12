pipeline {
    agent {label 'agent-1'}
      
    stages {
        stage('clone') {
            steps {
                   cleanWs()
                sh 'git clone https://github.com/mahadevlakhera/java-proj-sprng.git'
            }
        }
        stage('build') {
            steps {
                   sh'''
                     cd java-proj-sprng
                     mvn package
                     '''
             
            }
        }
    }
}




