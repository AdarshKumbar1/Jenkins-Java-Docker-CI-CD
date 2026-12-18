pipeline{
    agent any
        stages{
            stage("Cloning the Github Repository"){
                steps{
                    git branch: 'main', changelog: false, poll: false, url: 'https://github.com/theshubhamgour/jenkins-tutorial'
                }    
            }
            stage("build"){
                steps{
                    dir('3-java-jenkins-docker-app'){
                        sh 'mvn clean package'
                    }
                }
            }
            stage("test"){
                steps{
                    dir('3-java-jenkins-docker-app'){
                        sh 'mvn test'
                    }
                    
                }
            }
            stage("compile"){
                steps{
                    dir('3-java-jenkins-docker-app'){
                        sh 'mvn compile'
                    }
                    
                }
            }
            stage("docker image build"){
                steps{
                    dir('3-java-jenkins-docker-app'){
                        sh 'docker build -t java-jenkins-docker:latest .'
                    }
                    
                }
            }
            stage("docker run"){
                steps{
                    dir('3-java-jenkins-docker-app'){
                        sh 'docker run --rm java-jenkins-docker:latest'
                    }
                    
                }
            }
        }
}