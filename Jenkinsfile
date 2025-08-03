def gv

pipeline {
    agent any
    tools {
        maven "M3"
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
                    //gv.buildImage()
                }
            }
        }
        stage("deploy image") {
            steps {
                script {
                    echo "deploying"
                    //gv.deployApp();
                }
            }
        }
    }   
}