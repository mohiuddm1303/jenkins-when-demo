pipeline {
    agent any

    parameters {
        booleanParam(name: 'RUN_STAGE', defaultValue: false, description: 'Run Stage 2?')
    }

    stages {
        stage('Stage 1 - Always Run') {
            steps {
                echo "This stage always runs"
            }
        }

        stage('Stage 2 - Only if Parameter is TRUE') {
            when {
                expression { params.RUN_STAGE == true }
            }
            steps {
                echo "RUN_STAGE is TRUE — running Stage 2!"
            }
        }

        stage('Stage 3 - Only on main Branch') {
            when {
                branch 'main'
            }
            steps {
                echo "This is the main branch — Stage 3 running!"
            }
        }

        stage('Stage 4 - Skip on main Branch') {
            when {
                not { branch 'main' }
            }
            steps {
                echo "Branch is NOT main — running Stage 4!"
            }
        }
    }
}

