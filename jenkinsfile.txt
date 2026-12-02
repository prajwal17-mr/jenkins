pipeline{
    agent any
    stages{
        stage('checkout'){
            steps{
                checkout scm
            }
        }
        stage('build'){
            steps{
                echo 'compiling java application'
                bat 'javac App.java AppTest.java'
            }
        }
        stage('Test'){
            steps{
                echo 'Executing automated tests'
                bat 'java -cp . AppTest'
            }
        }
        stage('Run application'){
            steps{
                echo 'Running java application'
                bat 'java -cp . App'
            }
        }
    }
    post{
        success{
            echo 'CI pipeline completed successfully'
        }
        failure{
            echo 'CI pipeline failed'
        }
    }
}