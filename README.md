pipeline {
    agent any

    stages {
        stage('GitHub Connection') {
            steps {
                git branch: 'main',
                    url: ' https://github.com/Soujanya-17/GIT-Experiment-2.git'
            }
        }

        stage('Math Calculation') {
            steps {
                echo 'Calculating Sum of Two Numbers'

                bat 'python -c "a=10; b=20; print(\'Sum =\', a+b)"'
            }
        }

        stage('Completed') {
            steps {
                echo 'Program Executed Successfully!'
            }
        }
    }
}
