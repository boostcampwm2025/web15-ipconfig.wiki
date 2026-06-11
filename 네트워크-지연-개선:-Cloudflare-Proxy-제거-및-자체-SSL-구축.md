## 1. 개요 (Overview)

본 문서는 실시간 동기화 서비스의 핵심 요구사항인 **Low Latency(저지연)**를 확보하기 위해, 외부 네트워크 아키텍처를 변경한 트러블 슈팅 기록 및 가이드입니다.

- **목표:** 네트워크 지연(Latency) 최소화 및 안정적인 실시간 연결 보장
    
- **변경 사항:** Cloudflare `Proxied` 모드 해제(DNS Only) 및 NCP 인스턴스 내 `Certbot` 기반 자체 SSL 적용
    
- **결과:** 평균 지연 시간 **144ms → [약 XXms]** 로 단축 (약 XX% 성능 향상)
    

## 2. 문제 상황 (Problem Context)

실시간 협업 툴의 특성상 빠른 응답 속도가 필수적이나, 초기 배포 후 높은 네트워크 지연이 관측되었습니다.

### 2.1. 지연 시간 측정 결과 (변경 전)

`ping` 테스트 결과 평균 **144ms** 이상의 지연이 발생하여, 실시간성을 보장하기 어려운 수준임이 확인되었습니다.

```
--- teamconfig.work ping statistics ---
10 packets transmitted, 10 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 134.938/144.141/178.079/13.753 ms
```

### 2.2. 원인 분석 (Traceroute)

경로 추적 결과, Cloudflare Edge 서버를 경유하는 과정에서 급격한 지연(Latency Spike)이 발생하고 있었습니다.

- **Hop 7~9:** Cloudflare 라우팅 구간에서 약 130ms 소요
    
- **분석:** Cloudflare의 Proxied 모드는 보안 및 SSL 편의성을 제공하지만, 추가적인 라우팅 홉(Hop)으로 인해 국내 접속 시 불필요한 지연을 유발함.
    

```
 7  112.174.87.130 (112.174.87.130)  139.488 ms  <-- Latency 급증
...
10  172.67.130.24 (172.67.130.24)    132.478 ms  <-- Cloudflare Edge
```

## 3. 해결 방안 (Solution)

Cloudflare를 **DNS Only** 모드로 전환하여 불필요한 프록시 과정을 제거하고, NCP(Naver Cloud Platform) 인스턴스에서 직접 SSL 인증서를 관리하는 구조로 변경했습니다.

### 3.1. 아키텍처 변경

1. **Cloudflare:** DNS 레코드 설정에서 Proxy Status를 `Proxied` → `DNS Only`로 변경
    
2. **Server:** Host 서버에 `Certbot` 설치 및 Nginx 연동
    

### 3.2. 적용 가이드 (Step-by-Step)

#### Step 1: Certbot 설치 및 사전 준비 (Host Server)

인증서 발급을 위해 Host 서버에 Certbot을 설치하고 Webroot 디렉터리를 생성합니다.

```
# Certbot 설치
sudo apt install certbot -y

# Webroot 폴더 생성
sudo mkdir -p /var/www/certbot
```

#### Step 2: SSL 인증서 발급

초기 발급은 `standalone` 방식으로 진행합니다. (80 포트가 비어있어야 할 수 있으므로, 실행 전 Nginx 잠시 중지 권장)

```
sudo certbot certonly --standalone -d teamconfig.work --email <관리자이메일> --agree-tos --no-eff-email
```

#### Step 3: Docker Compose 설정 수정

Host의 인증서 파일과 갱신 폴더를 Nginx 컨테이너와 공유하기 위해 Volume을 마운트합니다.

```
  frontend:
    image: ${NCP_REGISTRY_ENDPOINT}/${FRONTEND_IMAGE}
    container_name: web15-ipconfig-frontend
    ports:
      - '80:80'
      - '443:443'
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt
      - /var/www/certbot:/var/www/certbot
```

#### Step 4: Nginx 설정 변경 (HTTPS 적용)

Cloudflare가 해주던 리다이렉트와 SSL 처리를 직접 설정합니다.

```
server {
  listen 80;
  server_name teamconfig.work;

  location /.well-known/acme-challenge/ {
      root /var/www/certbot;
  }

  location / {
      return 301 https://$host$request_uri;
  }
}

server {
  listen 443 ssl;
  server_name teamconfig.work;

  ssl_certificate /etc/letsencrypt/live/teamconfig.work/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/teamconfig.work/privkey.pem;

  ssl_protocols TLSv1.2 TLSv1.3;
  ssl_ciphers HIGH:!aNULL:!MD5;
    
    # ... 기존 라우팅 설정 ...
}
```

#### Step 5: 인증서 자동 갱신 등록

Let's Encrypt 인증서는 90일 만료이므로, `crontab`을 통해 매월 1일 갱신을 시도하고 Nginx를 리로드합니다.

```
# Crontab 편집: sudo crontab -e
0 3 1 * * /usr/bin/certbot renew --webroot -w /var/www/certbot --post-hook "/usr/bin/docker exec web15-ipconfig-frontend nginx -s reload" >> /var/log/certbot-renew.log 2>&1
```

## 4. 적용 결과 (Result)

### 4.1. 지연 시간 개선 확인

아키텍처 변경 후 동일 환경에서 Latency를 재측정한 결과입니다.

```
--- teamconfig.work ping statistics ---
10 packets transmitted, 10 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 5.525/8.787/15.095/2.581 ms
```

### 4.2. 결론

- Cloudflare Proxy 제거를 통해 불필요한 라우팅 홉을 줄여 **응답 속도를 획기적으로 개선**했습니다.
    
- 자체 SSL 관리 파이프라인(자동 갱신 포함)을 구축하여 보안성을 유지하면서도 성능 최적화를 달성했습니다.