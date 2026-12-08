# SILVERCARE 인프라 저장소

Docker Compose, Nginx, PostgreSQL, 배포 워크플로와 운영 스크립트를 관리하는 저장소입니다.

> 배포 및 계획 문서는 기존 인프라 기준 자료를 바탕으로 옮겼습니다. 여기에 담긴 구성과 점검 절차는 참고 자료이며, 이 저장소가 실제 운영 환경에 배포되었음을 뜻하지 않습니다. 운영 절차를 따르기 전에 AWS 계정, 리전, 도메인, 이미지 이름, 비밀값과 릴리스 커밋을 확인하세요. 예시에 쓰인 `example.com`은 자리표시자입니다.

## 구성도

```mermaid
flowchart LR
    User[사용자: 브라우저 / PWA] -->|HTTPS 443| Nginx[Nginx 역방향 프록시]
    Nginx --> Web[웹 화면]
    Nginx --> Backend[Spring 서버]
    Backend --> DB[(PostgreSQL + pgvector)]
    Backend --> AI[FastAPI AI 서버]
    AI --> S3[(비공개 S3 문서 저장소)]
    Actions[GitHub Actions 자동화] -->|이미지 빌드 및 게시| Registry[컨테이너 이미지 저장소]
    Registry -->|버전 고정 이미지| EC2[EC2 서버 + Docker Compose]
    EC2 --> Nginx
```

외부에 공개하는 진입점은 Nginx로 제한하고, 애플리케이션과 데이터베이스 포트는 내부 컨테이너 네트워크에서만 사용하세요.

## 저장소 구성

- `.github/workflows/`: 이미지 릴리스 및 스토리지 점검
- `docker/`, `compose.production.yml`: 서비스 이미지와 실행 구성
- `nginx/`, `postgres/`: 역방향 프록시 및 데이터베이스 초기화
- `scripts/`: 로컬 설정, 배포, 백업, 마이그레이션 및 검증 스크립트
- `DEPLOYMENT_GUIDE.md`, `EC2_SYDNEY.md`: 운영 절차
- `S3_DOCUMENT_STORAGE.md`, `AUDIT.md`, `RESULTS.md`: 스토리지, 검토 및 기존 검증 기록
- `planning/`: 인프라 대안 및 비용 산정 자료

## 배포 전 확인

1. 대상 AWS 계정, 리전, 도메인, 인스턴스, DNS와 예산을 확인합니다.
2. 승인된 배포 환경에 맞게 `.env.production.example`의 값을 설정합니다. 실제 비밀값이 들어간 환경 파일은 커밋하지 마세요.
3. 프런트엔드, 백엔드, AI 이미지 주소와 변경 불가능한 릴리스 다이제스트를 확인합니다.
4. GitHub Actions 저장소 변수 `DOCKERHUB_USERNAME`과 비밀값 `DOCKERHUB_TOKEN`을 설정하고, 서버 자격 증명은 저장소 밖에서 관리합니다. 인증 정보, Firebase 서비스 계정, 의료 문서와 백업 파일을 저장소에 추가하지 마세요.
5. 배포 안내의 점검을 다시 수행하고 기존 검증 기록을 새 환경에서 확인한 결과로 갱신합니다.

환경 템플릿의 `DOMAIN=replace-with-real-domain`은 승인된 호스트 이름을 설정하라는 표시입니다. 예시 도메인으로 배포하지 마세요.

## 애플리케이션 저장소

- 프런트엔드: [저장소 열기](https://github.com/Gyote-team/silvercare-frontend)
- 백엔드: [저장소 열기](https://github.com/Gyote-team/silvercare-backend)
- AI 백엔드: [저장소 열기](https://github.com/Gyote-team/silvercare-AI-backend)

## 로컬 검증

격리된 Docker Compose 검증 절차는 `DEPLOYMENT_GUIDE.md`를 참고하세요. 합성 데이터와 테스트용 자격 증명만 사용하세요.