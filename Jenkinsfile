pipeline {
    agent any

    stages {
        stage('Cloner le site HTML') {
            steps {
                git 'https://github.com/TON_USER/mon-site-3pages.git'
            }
        }

        stage('Déployer sur Nginx') {
            steps {
                sh '''
                sudo rm -rf /var/www/html/*
                sudo cp -r * /var/www/html/
                sudo systemctl reload nginx
                '''
            }
        }
    }
}
