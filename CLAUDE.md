# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

시스템 로그를 실시간으로 수집, 분석하고 시각화하는 웹 기반 어드민 페이지입니다.
Frontend는 React + TypeScript + Vite로, Backend는 Node.js + Express + MongoDB로 구성된 풀스택 애플리케이션입니다.

## 주요 명령어

### Frontend 개발
```bash
cd frontend
npm install              # 의존성 설치
npm run dev             # 개발 서버 실행 (http://localhost:3000)
npm run build           # 프로덕션 빌드
npm run preview         # 빌드된 파일 미리보기
```

### Backend 개발
```bash
cd backend
npm install              # 의존성 설치
npm run dev             # 개발 서버 실행 (http://localhost:5000)
npm run build           # TypeScript 컴파일
npm start               # 프로덕션 실행
```

### Docker 실행
```bash
docker-compose up -d            # 전체 스택 실행
docker-compose down             # 전체 스택 종료
docker-compose logs -f          # 로그 확인
docker-compose restart backend  # 특정 서비스 재시작
```

## 아키텍처 구조

### Frontend (React + TypeScript)
- **components/**: 재사용 가능한 UI 컴포넌트 (버튼, 테이블, 차트 등)
- **pages/**: 라우트별 페이지 컴포넌트 (대시보드, 로그 검색, 통계 등)
- **services/**: API 통신 로직 (Axios 인스턴스, API 엔드포인트 호출)
- **hooks/**: Custom React Hooks (로그 데이터 fetching, 필터링 등)
- **utils/**: 유틸리티 함수 (날짜 포맷팅, 로그 파싱 등)
- **types/**: TypeScript 타입 정의 (로그 모델, API 응답 타입 등)

### Backend (Express + MongoDB)
- **controllers/**: HTTP 요청 처리 및 응답 반환
- **models/**: Mongoose 스키마 및 모델 정의 (로그 데이터 구조)
- **routes/**: API 엔드포인트 라우팅 정의
- **services/**: 비즈니스 로직 (로그 수집, 분석, 통계 계산)
- **middleware/**: 인증, 에러 핸들링, 로깅 미들웨어
- **config/**: 환경 변수, DB 연결 설정

### 데이터 흐름
1. Winston으로 시스템 로그 수집 → MongoDB 저장
2. Frontend에서 API 요청 → Backend 컨트롤러 처리
3. 서비스 계층에서 MongoDB 쿼리 → 로그 데이터 반환
4. Frontend에서 Chart.js로 시각화

## 환경 변수

### Backend (.env)
- `PORT`: 서버 포트 (기본: 5000)
- `MONGODB_URI`: MongoDB 연결 문자열
- `JWT_SECRET`: JWT 토큰 시크릿 키
- `LOG_LEVEL`: Winston 로그 레벨 (info, debug, error)

### Frontend (.env)
- `VITE_API_URL`: Backend API 서버 주소 (기본: http://localhost:5000)

## 기술 스택 버전
- Node.js: 18.16.0
- React: 18.2.0
- TypeScript: 5.0.0
- Express: 4.18.2
- MongoDB: 6.0.0
- Vite: 4.3.0
