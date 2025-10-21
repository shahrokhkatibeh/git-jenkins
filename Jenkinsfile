pipeline{
    agent any 

    stage{
        stage('code Checkout'){
            steps{
                echo "checking out code from git repository"
                checkout scm
            }
        }
    }
}
        stage('Run Python Script'){
            steps{
                echo "Running the python script from the git repository"
                sh 'python3 numbers .py'
            }
        }       
    }
    post { 
        always {
            echo 'pipeline execution completed'
        }
    }