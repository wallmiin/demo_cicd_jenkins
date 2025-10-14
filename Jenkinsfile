pipeline {
  agent any

  /* === Bạn có thể đổi biến dưới đây cho phù hợp môi trường === */
  environment {
    // API URL build cho FE (dùng làm ARG VITE_API_URL)
    API_URL_FOR_FE = "http://localhost:8000"  // đổi nếu cần: ví dụ http://api.your-domain

    // Local tags (tên tạm trong máy Jenkins)
    BACKEND_LOCAL = "demo-backend-local"
    FRONTEND_LOCAL = "demo-frontend-local"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/main']],   // đổi thành */master nếu repo dùng master
          userRemoteConfigs: [[
            url: 'https://github.com/wallmiin/demo_cicd_jenkins.git'
            // credentialsId: 'github-pat' // BỎ comment nếu repo PRIVATE
          ]]
        ])
      }
    }

    stage('Build backend image') {
      steps {
        sh '''
          echo "=== BUILD BACKEND ==="
          cd backend
          docker build -t ${BACKEND_LOCAL}:latest .
        '''
      }
    }

    stage('Build frontend image') {
      steps {
        sh '''
          echo "=== BUILD FRONTEND ==="
          cd frontend
          # truyền ARG VITE_API_URL cho Dockerfile của bạn
          docker build \
            --build-arg VITE_API_URL=${API_URL_FOR_FE} \
            -t ${FRONTEND_LOCAL}:latest .
        '''
      }
    }

    stage('Login & Tag & Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
          usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {

          sh '''
            echo "=== DOCKER LOGIN ==="
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

            echo "=== TẠO TAGS THEO GIT SHA ==="
            GIT_SHA=$(git rev-parse --short HEAD)

            # Tên full repository trên Hub
            BACKEND_FULL="docker.io/$DOCKER_USER/fullstack-backend"
            FRONTEND_FULL="docker.io/$DOCKER_USER/fullstack-frontend"

            echo "=== TAG BACKEND ==="
            docker tag ${BACKEND_LOCAL}:latest ${BACKEND_FULL}:latest
            docker tag ${BACKEND_LOCAL}:latest ${BACKEND_FULL}:$GIT_SHA

            echo "=== TAG FRONTEND ==="
            docker tag ${FRONTEND_LOCAL}:latest ${FRONTEND_FULL}:latest
            docker tag ${FRONTEND_LOCAL}:latest ${FRONTEND_FULL}:$GIT_SHA

            echo "=== PUSH BACKEND ==="
            docker push ${BACKEND_FULL}:latest
            docker push ${BACKEND_FULL}:$GIT_SHA

            echo "=== PUSH FRONTEND ==="
            docker push ${FRONTEND_FULL}:latest
            docker push ${FRONTEND_FULL}:$GIT_SHA

            echo "Done."
          '''
        }
      }
    }
  }
}
