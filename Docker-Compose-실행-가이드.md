# Docker Compose 실행 가이드

이 문서는 `docker-compose`를 사용하여 프로젝트의 프론트엔드와 백엔드 개발 환경을 설정하고 실행하는 방법을 안내합니다.

## 사전 요구 사항

- [Docker](https://www.docker.com/get-started)가 설치되어 있어야 합니다.

## 실행 방법

1.  프로젝트의 루트 디렉토리에서 다음 명령어를 실행하여 Docker 컨테이너를 빌드하고 실행합니다.

    ```bash
    docker-compose up --build
    ```

2.  실행이 완료되면 다음 주소로 접속할 수 있습니다.

    -   **Frontend (Vite + React):** `http://localhost:5173`
    -   **Backend (NestJS):** `http://localhost:3000`

3.  개발 환경을 중지하려면 터미널에서 `Ctrl + C`를 누르고, 다음 명령어로 컨테이너와 네트워크를 완전히 제거할 수 있습니다.

    ```bash
    docker-compose down
    ```

---

## 주요 설정 상세

### Vite 서버 호스트 설정 (`frontend/vite.config.ts`)

Docker 컨테이너 내에서 Vite 개발 서버를 실행할 때, 외부에서 접근 가능하도록 호스트를 설정해야 합니다.

```typescript
// frontend/vite.config.ts
export default defineConfig({
  // ...
  server: {
    host: '0.0.0.0',
  },
});
```

`host: '0.0.0.0'` 설정은 Vite 서버가 컨테이너의 모든 네트워크 인터페이스에서 연결을 수신하도록 합니다. 이 설정을 통해 `docker-compose.yml`에 정의된 `5173:5173` 포트 포워딩이 정상적으로 동작하여, 호스트 머신(개발자 PC)의 웹 브라우저에서 `localhost:5173`으로 접속했을 때 컨테이너 내부의 Vite 서버에 도달할 수 있습니다.

### 프론트엔드 파일 변경 감지를 위한 Polling 설정

`docker-compose.yml`의 프론트엔드 서비스에는 다음과 같은 환경 변수가 설정되어 있습니다.

```yaml
# docker-compose.yml
services:
  frontend:
    # ...
    environment:
      - WATCHPACK_POLLING=true
      - CHOKIDAR_USEPOLLING=true
```

**이유:**

Docker 볼륨을 사용하여 호스트 머신의 소스 코드를 컨테이너와 공유할 때, 호스트에서 발생한 파일 변경 이벤트가 컨테이너의 파일 시스템으로 즉시 전달되지 않는 경우가 많습니다. 이로 인해 Vite의 HMR(Hot Module Replacement) 기능이 제대로 작동하지 않을 수 있습니다.

`CHOKIDAR_USEPOLLING=true` 또는 `WATCHPACK_POLLING=true` 환경 변수는 Vite의 파일 감시 시스템(Chokidar)이 파일 시스템 이벤트를 기다리는 대신, 주기적으로 파일의 변경 여부를 직접 확인하는 **Polling 방식**으로 작동하도록 강제합니다. 이를 통해 Docker 환경에서도 소스 코드 수정 시 HMR이 안정적으로 동작하게 됩니다.