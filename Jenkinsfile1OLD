pipeline{
    agent any
    stages{
        stage('github validation new'){
          steps{
                 git url: 'https://github.com/abhay987kumar/addressbook-cicd-project'
          }
        }
        stage('compiling the code'){
          steps{
                 sh 'mvn compile'
          }
        }
        stage('testing the code'){
            steps{
                sh 'mvn test'
            }
        }
        stage('qa of the code'){
            steps{
                sh 'mvn pmd:pmd'
            }
        }
        stage('package'){
            steps{
                sh 'mvn package'
            }
        }
        stage("deploy the project on tomcat"){
            steps{
                sh "sudo mv /var/lib/jenkins/workspace/Automation/target/addressbook.war /home/abhay/apache-tomcat-9.0.122/webapps/"
            }
        }
    }
}
