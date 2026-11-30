pipeline {
    agent any

    environment {
        IMAGE_NAME   = 'YOUR_DOCKERHUB_USERNAME/kanban-dashboard'
        IMAGE_TAG    = "${env.BUILD_NUMBER}"
        CONTAINER    = 'kanban-app'
        APP_PORT     = '3000'          // host port -> container 8080
        REGISTRY_CRED = 'dockerhub-creds'   // Jenkins credential ID (username/password)
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHA = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                }
            }
        }

        stage('Docker Build & Tag') {
            steps {
                sh '''
                  docker build -t $IMAGE_NAME:$IMAGE_TAG -t $IMAGE_NAME:$GIT_SHA .
                '''
            }
        }

        stage('Registry Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.REGISTRY_CRED,
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push $IMAGE_NAME:$IMAGE_TAG
                      docker push $IMAGE_NAME:$GIT_SHA
                      docker logout
                    '''
                }
            }
        }

        stage('Deploy (blue-green)') {
            steps {
                script {
                    // remember what is currently running so we can roll back
                    env.PREV_IMAGE = sh(returnStdout: true,
                        script: "docker inspect -f '{{.Config.Image}}' $CONTAINER 2>/dev/null || true").trim()
                }
                sh '''
                  docker pull $IMAGE_NAME:$IMAGE_TAG
                  docker rm -f ${CONTAINER}-new 2>/dev/null || true

                  # start NEW container beside the old one on a temp port
                  docker run -d --name ${CONTAINER}-new \
                    --memory=256m --cpus=0.5 \
                    --restart unless-stopped \
                    -p 3001:8080 \
                    $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                  for i in $(seq 1 12); do
                    STATUS=$(docker inspect -f '{{.State.Health.Status}}' ${CONTAINER}-new)
                    echo "health: $STATUS"
                    [ "$STATUS" = "healthy" ] && break
                    sleep 5
                  done
                  [ "$STATUS" = "healthy" ] || { echo "Container not healthy"; exit 1; }
                  curl -fsS http://localhost:3001/ > /dev/null
                '''
            }
        }

        stage('Switch Traffic') {
            steps {
                sh '''
                  # new container is healthy -> retire the old one, bring new to the real port
                  docker rm -f $CONTAINER 2>/dev/null || true
                  docker rm -f ${CONTAINER}-new
                  docker run -d --name $CONTAINER \
                    --memory=256m --cpus=0.5 \
                    --restart unless-stopped \
                    -p $APP_PORT:8080 \
                    $IMAGE_NAME:$IMAGE_TAG
                  sleep 8
                  curl -fsS http://localhost:$APP_PORT/healthz
                '''
            }
        }
    }

    post {
        success {
            echo "Deployed $IMAGE_NAME:$IMAGE_TAG successfully"
        }
        failure {
            echo 'Pipeline failed - rolling back'
            sh '''
              docker rm -f ${CONTAINER}-new 2>/dev/null || true
              if ! docker ps --format '{{.Names}}' | grep -qx $CONTAINER; then
                if [ -n "$PREV_IMAGE" ]; then
                  docker run -d --name $CONTAINER --memory=256m --cpus=0.5 \
                    --restart unless-stopped -p $APP_PORT:8080 $PREV_IMAGE
                  echo "Rolled back to $PREV_IMAGE"
                fi
              fi
            '''
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
