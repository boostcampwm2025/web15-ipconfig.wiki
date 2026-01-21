### 1. 배경 (Background)
* **유휴 자원 활용:** 현재 운영 중인 인스턴스에 실 사용자가 적어 자원 여유 발생
* **목적:** 남는 자원을 활용하여 자동화 도구 **n8n**을 구축하기로 결정

### 2. 배포 설정 (Configuration)
기존 배포 인스턴스에 Docker를 활용하여 컨테이너로 배포

```yml
services:
  n8n:
    image: n8nio/n8n:latest
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_LISTEN_ADDRESS=0.0.0.0
      - NODE_ENV=production
      - N8N_PROTOCOL=https
      # WEBHOOK_URL을 도메인 기준으로 변경 (매우 중요)
      - WEBHOOK_URL=https://${N8N_HOST}/
      - GENERIC_TIMEZONE=${GENERIC_TIMEZONE}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}

      # ----------------------------------------
      # 🧹 데이터 자동 삭제 (Pruning) 설정
      # ----------------------------------------
      - EXECUTIONS_DATA_PRUNE=true
      - EXECUTIONS_DATA_MAX_AGE=168
      - EXECUTIONS_DATA_SAVE_ON_ERROR=all
      - EXECUTIONS_DATA_SAVE_ON_SUCCESS=all

      # ----------------------------------------
      # 🗄️ SQLite 최적화 설정
      # ----------------------------------------
      - DB_SQLITE_VACUUM_ON_STARTUP=true

    volumes:
      - ./n8n_data:/home/node/.n8n
```
**데이터 보관 정책**

한정된 인스턴스 스토리지 용량을 효율적으로 관리하기 위해 자동 삭제 정책을 적용
- 보관 기간: 최근 **7일 (168시간)**
- 보관 대상: 성공/실패한 모든 워크플로우 실행 로그
- 설정 이유: n8n은 기본적으로 모든 실행 로그를 DB(SQLite)에 저장. 이를 방치할 경우 용량 부족(Disk Full)으로 서버가 중단될 위험이 있어, 최근 7일간의 로그만 남기고 자동 삭제되도록 설정

> [!NOTE]
> 7일이 지난 실행 기록은 자동으로 삭제되니, 장기 보관이 필요한 중요한 데이터는 별도 시트나 DB로 저장하는 워크플로우를 구성해야 합니다.

### 3. 트러블슈팅: HTTPS 및 보안 설정
**문제 상황**
- n8n은 기본적으로 Secure Cookie를 사용하므로 HTTPS가 아닌 환경(HTTP)에서 접속 시 아래와 같은 오류가 발생하며 로그인이 불가능
    
    > _"Your n8n server is configured to use a secure cookie, however you are either visiting this via an insecure URL..."_
    
**해결 방안: Cloudflare 활용**

- 별도의 Nginx 리버스 프록시나 Certbot을 서버에 직접 설치하는 대신, Cloudflare Origin Rules를 활용

- Cloudflare Tunnel/Rules: 도메인으로 들어오는 요청을 포트포워딩하여 서버의 포트로 연결하고, Cloudflare의 SSL/TLS 인증을 통해 HTTPS 문제를 해결

### 4. 기대 효과
- 추후 팀 내 반복적인 업무(알림, 데이터 처리 등)를 n8n 워크플로우로 자동화 가능
- 추가 비용 없이 기존 인스턴스 효율 극대화