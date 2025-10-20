pipeline {
    agent any
    
    stages {
        stage("parallel stage") {
            parallel {
                stage("stage 1") {
                    steps {
                        sh """
                        echo "this is the first stage"
                        """
                    }
                }
                stage("stage 2") {
                    steps {
                        sh """
                        echo "this is the second stage"
                        """
                    }
                }
                stage("stage 3") {
                    steps {
                        sh """
                        echo "this is the third stage"
                        """
                    }
                }
            }
        }
        stage("sequential stage") {
            steps {
                sh """
                echo "this is the sequential stage"
                """
            }
        }
    }
}
