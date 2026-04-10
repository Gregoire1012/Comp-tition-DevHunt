pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Gregoire1012/Comp-tition-DevHunt.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build du projet...'
            }
        }

        stage('Test') {
            steps {
                echo 'Tests du projet...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Déploiement...'
            }
        }
    }
}
