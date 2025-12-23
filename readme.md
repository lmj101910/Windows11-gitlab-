# Windows 환경에서 GitLab 구축하기

## 개요
이 가이드는 Windows 환경에서 WSL2(Windows Subsystem for Linux 2)와 Docker를 사용하여 GitLab을 구축하는 방법을 단계별로 설명합니다.

## 사전 준비사항
- Windows 10 버전 2004 이상 또는 Windows 11
- 관리자 권한
- 최소 4GB RAM (8GB 이상 권장)
- 충분한 디스크 공간 (최소 20GB 이상)

## 1단계: WSL2 설치 (특정 드라이브 지정)

### 1.1 WSL 기능 활성화
PowerShell을 관리자 권한으로 실행하고 다음 명령어를 입력합니다:
```powershell
# WSL 기능 활성화
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

# Virtual Machine Platform 기능 활성화
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# 시스템 재부팅
Restart-Computer
```

### 1.2 WSL2를 기본 버전으로 설정
재부팅 후 PowerShell을 다시 관리자 권한으로 실행:
```powershell
wsl --set-default-version 2
```

### 1.3 특정 드라이브에 Ubuntu 설치

#### 방법 1: wsl --import 사용 (권장)

**단계 1: Ubuntu tar 파일 다운로드**
```powershell
# 다운로드할 임시 경로 설정
$downloadPath = "$env:TEMP\ubuntu-24.04.tar.gz"

# Ubuntu 24.04 rootfs 다운로드
Invoke-WebRequest -Uri "https://cloud-images.ubuntu.com/wsl/noble/current/ubuntu-noble-wsl-amd64-wsl.rootfs.tar.gz" -OutFile $downloadPath
```

**단계 2: 원하는 드라이브에 WSL 설치**
```powershell
# 설치할 드라이브 및 경로 지정 (예: D 드라이브)
$installPath = "D:\WSL\Ubuntu-24.04"
$distroName = "Ubuntu-24.04"

# 디렉토리 생성
New-Item -ItemType Directory -Path $installPath -Force

# WSL 배포판 가져오기
wsl --import $distroName $installPath $downloadPath --version 2

# 다운로드한 tar 파일 삭제 (선택사항)
Remove-Item $downloadPath
```

**단계 3: 기본 사용자 설정**
```powershell
# Ubuntu 실행
wsl -d Ubuntu-24.04

# Ubuntu 내부에서 실행:
# 사용자 추가 및 sudo 권한 부여
NEW_USER=your_username  # 원하는 사용자명으로 변경
adduser $NEW_USER
usermod -aG sudo $NEW_USER

# exit로 WSL 종료 후 Windows에서 기본 사용자 설정
exit
```
```powershell
# Windows PowerShell에서 기본 사용자 설정
# Ubuntu 24.04의 경우 설정 명령이 다를 수 있으므로 /etc/wsl.conf 사용
wsl -d Ubuntu-24.04 -u root bash -c "echo -e '[user]\ndefault=your_username' > /etc/wsl.conf"

# WSL 재시작하여 적용
wsl --shutdown
wsl -d Ubuntu-24.04
```

#### 방법 2: 기존 WSL 이동

이미 C 드라이브에 WSL이 설치되어 있는 경우:
```powershell
# 현재 설치된 배포판 확인
wsl --list --verbose

# 배포판 내보내기
$distroName = "Ubuntu-24.04"  # 실제 배포판 이름으로 변경
$exportPath = "D:\WSL\backup\ubuntu-export.tar"
wsl --export $distroName $exportPath

# 기존 배포판 제거
wsl --unregister $distroName

# 새 위치에 가져오기
$newInstallPath = "D:\WSL\Ubuntu-24.04"
New-Item -ItemType Directory -Path $newInstallPath -Force
wsl --import $distroName $newInstallPath $exportPath --version 2

# 백업 파일 삭제 (선택사항)
Remove-Item $exportPath
```

### 1.4 설치 확인
```powershell
# WSL 배포판 목록 및 상태 확인
wsl --list --verbose

# 설치 위치 확인 (레지스트리에서)
Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss | ForEach-Object {
    $distro = Get-ItemProperty $_.PSPath
    Write-Host "Name: $($distro.DistributionName)"
    Write-Host "Path: $($distro.BasePath)"
    Write-Host "---"
}
```

### 1.5 Ubuntu 초기 설정
```bash
# Ubuntu 실행
wsl -d Ubuntu-24.04

# 패키지 목록 업데이트
sudo apt update && sudo apt upgrade -y
```

## 2단계: Docker 설치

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
# HTTPS 연결 테스트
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

#### 3.1 Docker 사전 요구사항 설치
```bash
# 필수 패키지 설치
sudo apt install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

#### 3.2 Docker GPG 키 추가
```bash
# Docker의 공식 GPG 키 추가
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

#### 3.3 Docker 리포지토리 설정
```bash
# Docker 리포지토리 추가
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

#### 3.4 Docker Engine 설치
```bash
# 패키지 목록 업데이트
sudo apt update

# Docker Engine, containerd, Docker Compose 설치
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Docker 서비스 시작
sudo service docker start

# 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER

# 변경사항 적용을 위해 WSL 재시작
exit
```

PowerShell에서:
```powershell
wsl --shutdown
wsl -d Ubuntu-24.04
```

#### 3.5 Docker 설치 확인
```bash
# Docker 버전 확인
docker --version

# Docker 상태 확인
docker ps

# Docker 테스트
docker run hello-world
```

**정상 출력:**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

## 3단계: GitLab 설치 및 구성

### 3.1 GitLab 데이터 디렉토리 생성
```bash
# GitLab 데이터를 저장할 디렉토리 생성
sudo mkdir -p /srv/gitlab/{config,logs,data}
```

### 3.2 Docker Compose 파일 생성
```bash
# GitLab 디렉토리로 이동
cd /srv/gitlab

# docker-compose.yml 파일 생성
sudo nano docker-compose.yml
```

다음 내용을 입력합니다:
```yaml
version: '3.6'
services:
  gitlab:
    image: 'gitlab/gitlab-ce:latest'
    container_name: gitlab
    restart: always
    hostname: 'gitlab.local'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.local'
        # 이메일 설정 (선택사항)
        # gitlab_rails['smtp_enable'] = true
        # gitlab_rails['smtp_address'] = "smtp.gmail.com"
        # gitlab_rails['smtp_port'] = 587
        # gitlab_rails['smtp_user_name'] = "your-email@gmail.com"
        # gitlab_rails['smtp_password'] = "your-password"
        # gitlab_rails['smtp_domain'] = "smtp.gmail.com"
        # gitlab_rails['smtp_authentication'] = "login"
        # gitlab_rails['smtp_enable_starttls_auto'] = true
        # gitlab_rails['smtp_tls'] = false
        # gitlab_rails['gitlab_email_from'] = 'your-email@gmail.com'
    ports:
      - '80:80'
      - '443:443'
      - '22:22'
    volumes:
      - '/srv/gitlab/config:/etc/gitlab'
      - '/srv/gitlab/logs:/var/log/gitlab'
      - '/srv/gitlab/data:/var/opt/gitlab'
    shm_size: '256m'
```

저장하고 종료합니다 (Ctrl+X, Y, Enter).

### 3.3 GitLab 컨테이너 시작
```bash
# Docker Compose로 GitLab 시작
sudo docker compose up -d

# 컨테이너 상태 확인
sudo docker compose ps

# GitLab 로그 확인 (초기 설정에 5-10분 소요)
sudo docker compose logs -f
```

### 3.4 hosts 파일 설정 (Windows)

Windows의 hosts 파일을 편집하여 gitlab.local을 localhost로 매핑합니다.

관리자 권한으로 메모장을 실행하고 다음 파일을 엽니다:
```
C:\Windows\System32\drivers\etc\hosts
```

파일 끝에 다음 줄을 추가합니다:
```
127.0.0.1 gitlab.local
```

## 4단계: GitLab 초기 설정

### 4.1 초기 root 비밀번호 확인
```bash
# 초기 root 비밀번호 확인
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

### 4.2 GitLab 웹 인터페이스 접속

1. 웹 브라우저에서 `http://gitlab.local` 접속
2. 사용자명: `root`
3. 비밀번호: 이전 단계에서 확인한 비밀번호 입력
4. 로그인 후 즉시 비밀번호 변경 권장

### 4.3 GitLab 기본 설정

1. **Admin Area** → **Settings** → **General**
   - Sign-up restrictions 설정
   - Sign-in restrictions 설정

2. **Admin Area** → **Settings** → **Network**
   - Outbound requests 설정

## 5단계: 유용한 Docker 및 GitLab 명령어

### Docker Compose 명령어
```bash
# GitLab 중지
sudo docker compose stop

# GitLab 시작
sudo docker compose start

# GitLab 재시작
sudo docker compose restart

# GitLab 제거 (데이터는 유지)
sudo docker compose down

# GitLab 완전 제거 (데이터 포함)
sudo docker compose down -v
```

### GitLab 컨테이너 관리
```bash
# GitLab 컨테이너 bash 접속
sudo docker exec -it gitlab /bin/bash

# GitLab 설정 다시 로드
sudo docker exec -it gitlab gitlab-ctl reconfigure

# GitLab 상태 확인
sudo docker exec -it gitlab gitlab-ctl status

# GitLab 로그 확인
sudo docker exec -it gitlab gitlab-ctl tail
```

### 백업 및 복원
```bash
# GitLab 백업 생성
sudo docker exec -it gitlab gitlab-backup create

# 백업 파일은 /srv/gitlab/data/backups/ 에 저장됨
```

## 문제 해결

### WSL 관련
```powershell
# WSL 상태 확인
wsl --status

# WSL 재시작
wsl --shutdown
wsl -d Ubuntu-24.04

# WSL 버전 확인
wsl --list --verbose

# 특정 배포판의 WSL 버전 변경
wsl --set-version Ubuntu-24.04 2
```

### Docker 관련
```bash
# Docker 서비스 상태 확인
sudo service docker status

# Docker 서비스 재시작
sudo service docker restart

# Docker 로그 확인
sudo journalctl -u docker
```

### GitLab 관련
```bash
# GitLab 설정 파일 확인
sudo docker exec -it gitlab cat /etc/gitlab/gitlab.rb

# GitLab 버전 확인
sudo docker exec -it gitlab gitlab-rake gitlab:env:info

# GitLab 체크
sudo docker exec -it gitlab gitlab-rake gitlab:check
```

## 성능 최적화 팁

1. **WSL2 메모리 제한 설정**
   
   `C:\Users\YourUsername\.wslconfig` 파일 생성:
```ini
   [wsl2]
   memory=4GB
   processors=2
   swap=2GB
```

2. **GitLab 리소스 설정 조정**
   
   `/srv/gitlab/config/gitlab.rb` 파일에서:
```ruby
   puma['worker_processes'] = 2
   sidekiq['max_concurrency'] = 10
   postgresql['shared_buffers'] = "256MB"
```

## 추가 참고사항

- GitLab은 최소 4GB RAM이 필요하며, 8GB 이상을 권장합니다
- 초기 구동 시 5-10분 정도 소요될 수 있습니다
- Windows Defender 방화벽에서 포트 80, 443, 22를 허용해야 할 수 있습니다
- WSL2의 IP 주소는 재부팅 시 변경될 수 있습니다

## 참고 자료

- [GitLab 공식 문서](https://docs.gitlab.com/)
- [Docker 공식 문서](https://docs.docker.com/)
- [WSL 공식 문서](https://docs.microsoft.com/ko-kr/windows/wsl/)
