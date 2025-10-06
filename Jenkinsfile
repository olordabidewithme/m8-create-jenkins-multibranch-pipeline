def gv

pipeline {   
    agent any
    tools {
        maven 'maven-3.9.2'
    }
    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage("test") {
            steps {
                script {
                    gv.testApp()

                }
            }
        }


        stage("build jar") {
            steps {
                script {
		    when {
			expression {
				$BRANCH_NAME == "main"
			}
		    }
                    gv.buildJar()

                }
            }
        }

        stage("build image") {
            steps {
                script {
                    gv.buildImage()
                }
            }
        }

        stage("deploy") {
            steps {
                script {
		    when {
			expression {
				$BRANCH_NAME == "main"
			}
		    }
                    gv.deployApp()
                }
            }
        }               
    }
} 
