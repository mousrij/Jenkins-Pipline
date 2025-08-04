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

        
        stage('Git Push with Token') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'gitlab-token',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh """
                        git config --global user.name "jenkins"
                        git config --global user.email "jenkins@example.com"

                        git remote set-url origin https://${USER}:${PASS}@gitlab.com/mousrij.ensa/java-pipeline.git

                        git add .
                        git commit -m "ci: version bump"
                        git push origin HEAD:master
                    """
                }
            }
        }

        stage('Deploy') {
            environment{
                CONTAINER_NAME="${ECR_REGISTRY}/${ECR_REPO}"
                APP_NAME= "${ECR_REPO}"

            }
            steps{
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws_jenkins_accesskey']]){
                    script {
                        // Debug AWS credentials
                        sh "aws sts get-caller-identity"
                        
                        // Update kubeconfig to use EKS cluster
                        sh "aws eks update-kubeconfig --region ${AWS_REGION} --name eks-1"
                        
                        // Test kubectl connection
                        sh "kubectl cluster-info"
                        
                        // Create namespace if it doesn't exist
                        sh "kubectl create namespace test --dry-run=client -o yaml | kubectl apply -f - --validate=false"
                        
                        // Apply Kubernetes manifests
                        sh "envsubst < ./kubernetes/deployment.yaml | kubectl apply -n test -f - --validate=false"
                        sh "envsubst < ./kubernetes/service.yaml | kubectl apply -n test -f - --validate=false"
                        
                        // Verify deployment
                        echo "deployments "
                        sh 'kubectl get deployments -n test'
                        sh 'echo "listing clusters !!!"'
                        sh 'aws eks list-clusters --region ${AWS_REGION}'
                        sh 'kubectl get nodes'
                        sh 'kubectl get pods --all-namespaces'
                    }
                }
            }
        }
        
    }   
}