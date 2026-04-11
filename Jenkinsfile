pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Gregoire1012/Comp-tition-DevHunt.git'
            }
        }

        stage('Prepare Site') {
            steps {
                echo "Preparing static website..."
                sh 'ls -la'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying website..."
                sh 'echo "Site deployed successfully 🚀"'
            }
        }
    }

    post {
        success {
            echo "✅ Déploiement réussi !"
        }
        failure {
            echo "❌ Échec du pipeline"
        }
    }
}
