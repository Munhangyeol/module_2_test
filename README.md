# 시스템 로그 분석 웹 어드민

## 프로젝트 개요

시스템 로그를 실시간으로 수집, 분석하고 시각화하는 웹 기반 어드민 페이지입니다.
로그 검색, 필터링, 통계 분석 기능을 제공하여 시스템 모니터링 및 트러블슈팅을 지원합니다.

## 기술 스택

### Frontend
- React: 18.2.0
- TypeScript: 5.0.0
- Vite: 4.3.0
- React Router: 6.11.0
- Axios: 1.4.0
- Chart.js: 4.3.0 (로그 통계 시각화)
- Tailwind CSS: 3.3.0

### Backend
- Node.js: 18.16.0
- Express: 4.18.2
- TypeScript: 5.0.0
- MongoDB: 6.0.0 (로그 데이터 저장)
- Mongoose: 7.2.0
- Winston: 3.9.0 (로그 수집)

### DevOps
- Docker: 24.0.0
- Docker Compose: 2.18.0
- Nginx: 1.24.0

## 디렉토리 구조

```
module_2/
├── frontend/                 # React 프론트엔드
│   ├── src/
│   │   ├── components/      # UI 컴포넌트
│   │   ├── pages/           # 페이지 컴포넌트
│   │   ├── services/        # API 통신
│   │   ├── hooks/           # Custom Hooks
│   │   ├── utils/           # 유틸리티 함수
│   │   └── types/           # TypeScript 타입 정의
│   ├── public/
│   └── package.json
│
├── backend/                 # Express 백엔드
│   ├── src/
│   │   ├── controllers/    # 요청 처리 컨트롤러
│   │   ├── models/         # MongoDB 모델
│   │   ├── routes/         # API 라우트
│   │   ├── services/       # 비즈니스 로직
│   │   ├── middleware/     # 미들웨어
│   │   └── config/         # 설정 파일
│   └── package.json
│
├── docker/                  # Docker 설정
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └── nginx.conf
│
├── docker-compose.yml
└── README.md
```

## 포팅 메뉴얼

### 사전 요구사항
- Node.js 18.16.0 이상
- MongoDB 6.0.0 이상
- Docker 및 Docker Compose (선택사항)

### 로컬 개발 환경 설정

#### 1. 저장소 클론
```bash
git clone <repository-url>
cd module_2
```

#### 2. Backend 설정
```bash
cd backend
npm install
cp .env.example .env
# .env 파일에서 MongoDB 연결 정보 등 환경 변수 설정
npm run dev
```

#### 3. Frontend 설정
```bash
cd frontend
npm install
cp .env.example .env
# .env 파일에서 API 서버 주소 설정
npm run dev
```

### Docker를 이용한 배포

#### 1. Docker Compose로 전체 스택 실행
```bash
docker-compose up -d
```

#### 2. 서비스 접속
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- MongoDB: localhost:27017

#### 3. 로그 확인
```bash
docker-compose logs -f
```

### 환경 변수 설정

#### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/log-admin
JWT_SECRET=your-secret-key
LOG_LEVEL=info
```

#### Frontend (.env)
```
VITE_API_URL=http://localhost:5000
```

### 빌드 및 배포

#### Production 빌드
```bash
# Frontend
cd frontend
npm run build

# Backend
cd backend
npm run build
```

#### Production 실행
```bash
# Backend
cd backend
npm start

# Frontend는 빌드된 파일을 Nginx 또는 다른 웹 서버로 서빙
```
