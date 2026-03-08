pipeline {
    agent any

    parameters {
        string(name: 'ENV_NAME', defaultValue: 'dev', description: 'Enter environment name')
    }

    stages {
        stage('Test') {
            steps {
                echo "Environment is ${params.ENV_NAME}"
            }
        }
    }
}
