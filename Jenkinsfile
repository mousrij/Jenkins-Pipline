def gv

pipeline {
    agent any
    tools {
        maven "M3"
    }
    environment {
        AWS_REGION='eu-north-1'
        ECR_REGISTRY='909207748992.dkr.ecr.eu-north-1.amazonaws.com'
        ECR_REPO='jenkins-eks-k8s'
        

    }
    stages {
        stage("incriment version") {
            steps {
                script {
                    echo "incriment version"
                    sh 'mvn build-helper:parse-version versions:set \
                    -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                    versions:commit'
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.Image_name = "$version-$BUILD_NUMBER"
                    echo " image version :   ${env.Image_name}"
                }
            }
        }
        stage("build app") {
            steps {
                script {
                    echo "building jar"
                    sh 'mvn package'
                }
            }
        }
        stage("build image") {
            steps {
                script {
                    echo "building image"
                    sh "docker build -t $ECR_REGISTRY/$ECR_REPO:$Image_name ."
                }
            }
        }
        stage("login to EC2") {
            steps {
                script {
                    echo "deploying"
                      withCredentials([[ $class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws_jenkins_accesskey']]){
                            sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin  $ECR_REGISTRY"
                      }

                }
            }
        }

        stage("Push to ECR") {
            steps {
                script {
                    echo "Pushing image to ECR"
                    sh "docker push $ECR_REGISTRY/$ECR_REPO:$Image_name "
                    
                }
            }
        }

        stage("git commit version"){
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'gitlab-token-access', 
                        passwordVariable: 'PASS', 
                        usernameVariable: 'USER'
                    )]){

                    }
                    echo "commit to gitlab version"
                    sh 'git config --global user.email "jenkins@gmail.com"'
                    sh 'git config --global user.name "jenkins"'
                    sh 'git remote -v'
                    sh "git remote set-url origin https://${USER}:${PASS}@gitlab.com/mousrij.ensa/java-pipeline.git"

                        // Stage and commit changes
                    sh 'git add .'
                    sh 'git commit -m "ci: version bump"'

                    // Push the current branch (HEAD) to remote branch `jenkins-jobs`
                    sh 'git push origin HEAD:master'



                }
            }
        }
    }   
}