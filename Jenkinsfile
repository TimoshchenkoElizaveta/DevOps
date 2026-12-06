pipeline {
    agent any

    environment {
        ANSIBLE_HOST_KEY_CHECKING = 'false'
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                echo '--- Запуск Ansible: Подготовка (тег deploy) ---'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'run_playbook.yml',
                        inventory: 'hosts',
                        tags: 'deploy',
                        installation: 'ansible-default',
                        colorized: true
                    )
                }
            }
        }

        stage('Запуск приложений') {
            steps {
                echo '--- Запуск Ansible: Развертывание (тег up) ---'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'run_playbook.yml',
                        inventory: 'hosts',
                        tags: 'up',
                        installation: 'ansible-default',
                        colorized: true
                    )
                }
            }
        }
    }
}
