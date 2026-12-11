# DearVoice

## CI/CD Pipeline

Jenkins 기반 프론트엔드 및 백엔드 자동 빌드 파이프라인

### Pipeline Stages
- Checkout: GitHub 소스 코드 가져오기
- Prepare: 이미지 태그 생성
- Frontend Lint: ESLint 검사
- Frontend Build: 프론트엔드 빌드
- Backend Image Build: Docker 이미지 생성
- Backend Test: Django 검사 및 테스트

### Tech Stack
- Jenkins
- Docker
- React / Vite
- Python / Django
- Kubernetes / GKE
