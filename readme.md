# GitLab CE 설치 가이드 (Windows 11 + WSL2 + Docker)

## 목차
1. [환경 정보](#환경-정보)
2. [WSL2 설치](#wsl2-설치)
3. [Docker 설치](#docker-설치)
4. [WSL 마운트 설정 (E 드라이브 권한)](#wsl-마운트-설정)
5. [GitLab CE 설치](#gitlab-ce-설치)
6. [초기 접속 및 설정](#초기-접속-및-설정)

---

## 환경 정보

### 시스템 사양
- **OS**: Windows 11 Enterprise (Build 26100.7171)
- **C 드라이브**: 1.7TB (SSD)
- **D 드라이브**: 1.81TB (SSD)
- **E 드라이브**: 5.45TB (HDD)

### 설치 구조
```
Windows 11
├── C:\ (SSD) - WSL2 Ubuntu + Docker 실행 환경
└── E:\ (HDD) - GitLab 데이터 저장
    └── E:\git-server\gitlab\
        ├── config\
        ├── logs\
        └── data\
```

### 소프트웨어 버전
- WSL2: Ubuntu 24.04 LTS
- Docker: 28.2.2
- GitLab CE: latest

---

## WSL2 설치

### 1. WSL2 활성화 및 Ubuntu 설치

**PowerShell 관리자 권한으로 실행:**

```powershell
# Ubuntu 24.04 LTS 설치
wsl --install -d Ubuntu-24.04
```

**재부팅 후 Ubuntu 초기 설정:**
- 사용자 이름 입력
- 비밀번호 설정 (2회)

### 2. WSL 버전 확인

```powershell
wsl --list --verbose
```

**출력 예시:**
```
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

---

## Docker 설치

### 1. Ubuntu 패키지 업데이트

**WSL Ubuntu 터미널에서:**

```bash
# 시스템 업데이트
sudo apt-get update
sudo apt-get upgrade -y
```

### 2. CA 인증서 문제 해결 (필요시)

Docker 이미지 다운로드 시 SSL 인증서 오류가 발생할 수 있습니다.

#### 오류 증상

```bash
docker pull gitlab/gitlab-ce:latest

# 오류 메시지:
# Error response from daemon: Get "https://registry-1.docker.io/v2/": 
# tls: failed to verify certificate: x509: certificate signed by unknown authority
```

#### 원인

- 회사/조직의 프록시 서버가 MITM(중간자) SSL 인증을 사용하는 경우
- WSL2 Ubuntu가 해당 루트 CA 인증서를 신뢰하지 않음

#### 해결 방법 (블로그 참조: https://devhyen.tistory.com/26)

**1단계: 루트 CA를 Ubuntu 시스템에서 신뢰하도록 추가**

먼저 서버의 루트 CA 인증서를 추출합니다:

```bash
# 서버 인증서 체인 확인 및 루트 CA 추출
openssl s_client -connect example.com:443 -showcerts </dev/null 2>/dev/null | \
  awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/ {print $0; }' > example-root-ca.crt
```

**예시 (실제 사용 시 도메인 변경):**
```bash
# Docker Hub의 경우
openssl s_client -connect registry-1.docker.io:443 -showcerts </dev/null 2>/dev/null | \
  awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/ {print $0; }' > docker-hub-ca.crt
```

**2단계: Ubuntu의 신뢰할 수 있는 CA 목록에 추가**

```bash
# CA 인증서를 시스템 디렉토리로 복사
sudo cp docker-hub-ca.crt /usr/local/share/ca-certificates/

# CA 인증서 데이터베이스 업데이트
sudo update-ca-certificates
```

**출력 예시:**
```
Updating certificates in /etc/ssl/certs...
1 added, 0 removed; done.
```

**3단계: 확인**

```bash
# HTTPS 연결 테스ト
curl -v https://registry-1.docker.io/v2/

# 정상 응답:
# HTTP/1.1 200 OK
```

#### 대안: CA 인증서 완전 재설치 (간단한 방법)

회사 프록시가 아닌 일반적인 인증서 손상 문제인 경우:

```bash
# 1. 기존 CA 인증서 완전 제거
sudo apt-get remove --purge ca-certificates -y

# 2. CA 인증서 재설치
sudo apt-get install ca-certificates -y

# 3. 인증서 데이터베이스 갱신
sudo update-ca-certificates --fresh

# 4. 확인
curl https://registry-1.docker.io/v2/
```

### 3. Docker 설치

```bash
# Docker 설치 (Ubuntu 공식 저장소)
sudo apt-get install -y docker.io

# Docker 서비스 시작 및 활성화
sudo systemctl enable docker
sudo systemctl start docker

# 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER

# 그룹 변경사항 적용
newgrp docker
```

### 3. Docker 설치 확인

```bash
# Docker 버전 확인
docker --version

# Docker 상태 확인
docker ps
```

**정상 출력:**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

---

## WSL 마운트 설정

E 드라이브(Windows)를 WSL에서 사용하기 위해 Linux 권한(metadata) 활성화가 필요합니다.

### 문제 상황

기본 WSL 마운트는 Linux 권한(chown, chmod) 명령어를 지원하지 않습니다.
- GitLab 설치 시 `chgrp: Operation not permitted` 오류 발생

### 해결 방법

#### 1. /etc/wsl.conf 설정

**WSL Ubuntu에서:**

```bash
sudo nano /etc/wsl.conf
```

**다음 내용 입력:**

```ini
[boot]
systemd=true

[user]
default=wfd_admin

[automount]
enabled = true
root = /mnt/
options = "metadata,umask=22,fmask=11"
mountFsTab = false

[network]
generateHosts = true
generateResolvConf = true
```

**저장:** `Ctrl + O` → `Enter` → `Ctrl + X`

#### 2. .wslconfig 설정 (선택사항, 백업용)

**Windows PowerShell에서:**

```powershell
notepad $env:USERPROFILE\.wslconfig
```

**내용 입력:**

```ini
[wsl2]

[automount]
enabled = true
options = "metadata,umask=22,fmask=11"
```

#### 3. WSL 재시작

```powershell
# PowerShell에서
wsl --shutdown
Start-Sleep -Seconds 10
wsl
```

#### 4. 마운트 설정 확인

**WSL Ubuntu에서:**

```bash
mount | grep /mnt/e
```

**정상 출력 (metadata 포함 확인):**
```
E:\ on /mnt/e type 9p (rw,noatime,...,metadata;umask=22;fmask=11;...)
```

#### 5. 권한 테스트

```bash
# 테스트 파일 생성
sudo touch /mnt/e/test-permission.txt

# 소유자 변경 테스트
sudo chown root:root /mnt/e/test-permission.txt

# 확인
ls -la /mnt/e/test-permission.txt

# 정리
sudo rm /mnt/e/test-permission.txt
```

**오류 없이 실행되면 성공!**

---

## GitLab CE 설치

### 1. 데이터 디렉토리 생성

```bash
# E 드라이브에 GitLab 디렉토리 생성
sudo mkdir -p /mnt/e/git-server/gitlab/config
sudo mkdir -p /mnt/e/git-server/gitlab/logs
sudo mkdir -p /mnt/e/git-server/gitlab/data

# 확인
ls -la /mnt/e/git-server/gitlab/
```

### 2. GitLab CE 컨테이너 실행

```bash
sudo docker run -d \
  --hostname dw-gitlab \
  -p 80:80 -p 443:443 -p 2222:22 \
  --name gitlab \
  --restart always \
  -v /mnt/e/git-server/gitlab/config:/etc/gitlab \
  -v /mnt/e/git-server/gitlab/logs:/var/log/gitlab \
  -v /mnt/e/git-server/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

**옵션 설명:**
- `--hostname dw-gitlab`: 컨테이너 호스트명 (언더스코어 사용 불가, 하이픈만 가능)
- `-p 80:80`: HTTP 포트
- `-p 443:443`: HTTPS 포트
- `-p 2222:22`: SSH 포트 (Git push/pull)
- `--restart always`: 시스템 재부팅 시 자동 시작
- `-v`: 볼륨 마운트 (Windows E 드라이브 → 컨테이너 내부)

### 3. 설치 진행 확인

```bash
# 실시간 로그 확인
sudo docker logs -f gitlab
```

**기다릴 메시지:**
```
gitlab Reconfigured!
```

**예상 소요 시간:** 15-20분 (E 드라이브 HDD 사용 시)

**Ctrl + C로 로그 확인 중단 가능** (GitLab은 백그라운드 실행 계속)

### 4. 컨테이너 상태 확인

```bash
# 컨테이너 목록 확인
sudo docker ps
```

**정상 출력:**
```
CONTAINER ID   IMAGE                     STATUS
abc123...      gitlab/gitlab-ce:latest   Up X minutes (healthy)
```

`(healthy)` 상태가 되면 준비 완료!

---

## 초기 접속 및 설정

### 1. 웹 브라우저 접속

```
http://localhost
```

GitLab 로그인 화면이 나타나면 성공!

### 2. 초기 root 비밀번호 확인

**WSL 터미널에서:**

```bash
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

**출력 예시:**
```
Password: 5iveL!fe=Test123abc...
```

**⚠️ 이 비밀번호는 24시간 후 자동 삭제되므로 반드시 복사해두세요!**

### 3. 로그인

```
Username: root
Password: (위에서 확인한 비밀번호)
```

### 4. 비밀번호 변경 (필수)

로그인 후:
1. 우측 상단 프로필 아이콘 클릭
2. **Edit profile** 선택
3. 좌측 **Password** 클릭
4. 새 비밀번호 설정 및 저장

---

## 유용한 명령어

### GitLab 컨테이너 관리

```bash
# 컨테이너 시작
sudo docker start gitlab

# 컨테이너 중지
sudo docker stop gitlab

# 컨테이너 재시작
sudo docker restart gitlab

# 컨테이너 상태 확인
sudo docker ps

# 로그 확인
sudo docker logs gitlab
sudo docker logs -f gitlab  # 실시간

# GitLab 설정 재적용
sudo docker exec -it gitlab gitlab-ctl reconfigure

# GitLab 서비스 상태 확인
sudo docker exec -it gitlab gitlab-ctl status
```

### 백업

```bash
# GitLab 백업 생성
sudo docker exec -t gitlab gitlab-backup create

# 백업 파일 위치
ls -la /mnt/e/git-server/gitlab/data/backups/
```

### Docker 서비스 관리

```bash
# Docker 서비스 시작
sudo service docker start

# Docker 서비스 상태
sudo service docker status

# Docker 서비스 재시작
sudo service docker restart
```

---

## 문제 해결

### 1. Docker 이미지 다운로드 시 SSL 인증서 오류

**오류 메시지:**
```
Error response from daemon: Get "https://registry-1.docker.io/v2/": 
tls: failed to verify certificate: x509: certificate signed by unknown authority
```

**원인:**
- 회사/조직의 프록시 서버가 SSL 중간자 인증을 사용하는 경우
- WSL2 Ubuntu의 CA 인증서가 손상/누락된 경우

**해결 방법 (블로그 참조: https://devhyen.tistory.com/26):**

**방법 1: 특정 서버의 루트 CA 추가 (프록시 환경)**

```bash
# 1. 서버의 루트 CA 인증서 추출
openssl s_client -connect registry-1.docker.io:443 -showcerts </dev/null 2>/dev/null | \
  awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/ {print $0; }' > docker-root-ca.crt

# 2. 시스템 CA 디렉토리에 복사
sudo cp docker-root-ca.crt /usr/local/share/ca-certificates/

# 3. CA 인증서 업데이트
sudo update-ca-certificates

# 출력: Updating certificates in /etc/ssl/certs...
#       1 added, 0 removed; done.

# 4. 확인
curl -v https://registry-1.docker.io/v2/
# 정상: HTTP/1.1 200 OK
```

**방법 2: CA 인증서 완전 재설치 (일반적인 경우)**

```bash
# 1. CA 인증서 완전 제거
sudo apt-get remove --purge ca-certificates -y

# 2. CA 인증서 재설치
sudo apt-get install ca-certificates -y

# 3. 인증서 데이터베이스 갱신
sudo update-ca-certificates --fresh

# 4. Docker 재시작
sudo service docker restart

# 5. 테스트
docker pull hello-world
```

**참고:**
- 프록시 환경에서는 방법 1 사용
- 일반 환경에서는 방법 2 사용
- CA 인증서는 HTTPS 연결 시 서버 신뢰성을 검증
- `/usr/share/ca-certificates/`에 약 130개의 공인 CA 인증서 설치
- `/etc/ssl/certs/`에 심볼릭 링크 및 통합 파일 생성

### 2. GitLab이 시작되지 않을 때

```bash
# 로그 확인
sudo docker logs gitlab

# 컨테이너 재시작
sudo docker restart gitlab
```

### 3. 권한 오류 (chgrp: Operation not permitted)

```bash
# 마운트 옵션 재확인
mount | grep /mnt/e

# metadata가 있는지 확인
# 없으면 "WSL 마운트 설정" 섹션 다시 진행
```

### 4. 시스템 재부팅 후 GitLab 접속 안 될 때

```bash
# WSL 실행
wsl

# Docker 서비스 시작 (필요시)
sudo service docker start

# GitLab 컨테이너 확인
sudo docker ps -a

# 중지되어 있다면 시작
sudo docker start gitlab
```

### 5. 데이터 초기화 (완전히 새로 시작)

```bash
# 1. 컨테이너 삭제
sudo docker stop gitlab
sudo docker rm gitlab

# 2. 데이터 삭제
sudo rm -rf /mnt/e/git-server/gitlab/*

# 3. 디렉토리 재생성
sudo mkdir -p /mnt/e/git-server/gitlab/config
sudo mkdir -p /mnt/e/git-server/gitlab/logs
sudo mkdir -p /mnt/e/git-server/gitlab/data

# 4. GitLab 재설치 (위의 설치 명령어 다시 실행)
```

### 6. GitLab 완전 재설치 (이미지 포함)

컨테이너, 데이터, Docker 이미지를 모두 삭제하고 처음부터 재설치하는 방법입니다.

#### 상황
- GitLab이 정상 작동하지 않을 때
- 설정을 완전히 초기화하고 싶을 때
- Docker 이미지 손상이 의심될 때
- 깨끗한 상태에서 다시 시작하고 싶을 때

#### 재설치 과정

**1단계: 실행 중인 GitLab 컨테이너 중지 및 삭제**

```bash
# 컨테이너 상태 확인
sudo docker ps -a | grep gitlab

# GitLab 컨테이너 중지
sudo docker stop gitlab

# GitLab 컨테이너 삭제
sudo docker rm gitlab

# 확인 (gitlab이 목록에서 사라져야 함)
sudo docker ps -a
```

**2단계: GitLab Docker 이미지 삭제**

```bash
# 이미지 목록 확인
sudo docker images | grep gitlab

# GitLab 이미지 삭제
sudo docker rmi gitlab/gitlab-ce:latest

# 또는 강제 삭제
sudo docker rmi -f gitlab/gitlab-ce:latest

# 확인 (gitlab 이미지가 목록에서 사라져야 함)
sudo docker images
```

**3단계: E 드라이브 GitLab 데이터 완전 삭제**

```bash
# GitLab 데이터 디렉토리 확인
ls -la /mnt/e/git-server/gitlab/

# 모든 데이터 삭제
sudo rm -rf /mnt/e/git-server/gitlab/*

# 확인 (비어있어야 함)
ls -la /mnt/e/git-server/gitlab/
```

**4단계: 디렉토리 재생성**

```bash
# GitLab 디렉토리 재생성
sudo mkdir -p /mnt/e/git-server/gitlab/config
sudo mkdir -p /mnt/e/git-server/gitlab/logs
sudo mkdir -p /mnt/e/git-server/gitlab/data

# 확인
ls -la /mnt/e/git-server/gitlab/
# 출력: config, logs, data 디렉토리가 있어야 함
```

**5단계: GitLab 재설치**

```bash
# GitLab CE 컨테이너 실행
sudo docker run -d \
  --hostname dw-gitlab \
  -p 80:80 -p 443:443 -p 2222:22 \
  --name gitlab \
  --restart always \
  -v /mnt/e/git-server/gitlab/config:/etc/gitlab \
  -v /mnt/e/git-server/gitlab/logs:/var/log/gitlab \
  -v /mnt/e/git-server/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

**6단계: 설치 진행 확인**

```bash
# 실시간 로그 확인
sudo docker logs -f gitlab

# 기다릴 메시지: "gitlab Reconfigured!"
# 예상 시간: 15-20분
```

**7단계: 설치 완료 후 초기 설정**

```bash
# 초기 root 비밀번호 확인
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password

# 웹 브라우저 접속
# http://localhost

# 로그인
# Username: root
# Password: (위에서 확인한 비밀번호)
```

#### 재설치 체크리스트

- [ ] 컨테이너 중지 및 삭제 (`docker stop`, `docker rm`)
- [ ] Docker 이미지 삭제 (`docker rmi`)
- [ ] E 드라이브 데이터 삭제 (`rm -rf`)
- [ ] 디렉토리 재생성 (`mkdir -p`)
- [ ] GitLab 재설치 (`docker run`)
- [ ] 로그 확인 (`docker logs -f`)
- [ ] 초기 비밀번호 확인
- [ ] 웹 접속 및 로그인

#### 주의사항

⚠️ **데이터 백업**
- 재설치 시 모든 데이터(프로젝트, 사용자, 설정)가 삭제됩니다
- 중요한 데이터가 있다면 반드시 백업 후 진행하세요

```bash
# 백업 예시
sudo cp -r /mnt/e/git-server/gitlab /mnt/e/git-server/gitlab-backup-$(date +%Y%m%d)
```

⚠️ **시간 소요**
- 이미지 다운로드: 2-5분 (2.5GB)
- 초기 설정: 15-20분 (E 드라이브 HDD 사용 시)
- 총 약 20-25분 소요

⚠️ **디스크 공간**
- Docker 이미지: 약 2.5GB
- GitLab 초기 데이터: 약 3-5GB
- 총 약 6-8GB 필요

---

## 참고사항

### GitLab에 포함된 구성요소

GitLab CE는 다음 서비스들을 자동으로 포함하여 설치합니다:

- **Nginx**: 웹 서버
- **PostgreSQL**: 데이터베이스
- **Redis**: 캐시 및 세션 저장소
- **Gitaly**: Git 저장소 서버
- **Sidekiq**: 백그라운드 작업 처리
- **Prometheus**: 모니터링 시스템 (선택적)

### 디스크 공간

**예상 디스크 사용량:**
- 초기 설치: 약 3-5GB
- 운영 중: 프로젝트 수와 데이터에 따라 증가
- Prometheus 메트릭: 1-5GB (15일 보존)

### 성능 고려사항

**E 드라이브(HDD) 사용 시:**
- Git 저장소 자체는 HDD로 충분
- PostgreSQL은 SSD 권장이지만 HDD에서도 작동
- 웹 UI 반응속도가 SSD보다 느릴 수 있음
- 대부분의 작업은 정상적으로 수행 가능

**C 드라이브(SSD)로 변경 시:**
```bash
# 볼륨 경로만 변경
-v /opt/gitlab/config:/etc/gitlab \
-v /opt/gitlab/logs:/var/log/gitlab \
-v /opt/gitlab/data:/var/opt/gitlab \
```

---

## 추가 설정 (선택사항)

### SSH 키 등록

GitLab에서 Git 작업 시 SSH 사용:

```bash
# SSH 키 생성
ssh-keygen -t ed25519 -C "your.email@example.com"

# 공개키 복사 (Windows)
type %USERPROFILE%\.ssh\id_ed25519.pub

# GitLab에서: 프로필 → Preferences → SSH Keys → Add key
```

### Prometheus 비활성화 (필요시)

```bash
# GitLab 컨테이너 내부 접속
sudo docker exec -it gitlab bash

# 설정 파일 수정
vi /etc/gitlab/gitlab.rb

# 다음 줄 추가
prometheus['enable'] = false
prometheus_monitoring['enable'] = false

# 설정 적용
gitlab-ctl reconfigure
exit
```

---

## 라이선스

- **WSL2**: Microsoft (무료)
- **Ubuntu 24.04**: Canonical (무료, 오픈소스)
- **Docker (docker.io)**: Docker Inc. (무료, 오픈소스)
- **GitLab CE**: GitLab (무료, MIT 라이선스)

모든 구성요소는 개인 및 기업 환경에서 **무료**로 사용 가능합니다.

---

## 작성 정보

- **작성일**: 2025-12-22
- **환경**: Windows 11 Enterprise, WSL2 Ubuntu 24.04, Docker 28.2.2
- **GitLab 버전**: GitLab CE latest
