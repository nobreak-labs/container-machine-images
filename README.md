Container Machine Images
========================

이 저장소는 Apple Silicon Mac에서 가벼운 가상 머신(VM) 형태로 리눅스 컨테이너를 실행할 수 있게 해주는 Apple의 **[container](https://github.com/apple/container)** 도구를 위한 이미지 빌드 및 머신 관리 가이드입니다.

---

# 💡 1. 컨테이너 머신 이미지란?

Apple의 **container machine**은 일반 애플리케이션 컨테이너와 달리, 하나의 **독립된 리눅스 개발 환경(VM)**으로 컨테이너를 실행합니다. 
이를 위해 다음과 같은 통합 기능을 제공합니다:
- **호스트 홈 디렉토리 공유**: macOS의 홈 디렉토리(`$HOME`)가 내부 `/Users/<username>` 경로에 자동으로 마운트되어 맥에서 편집하고 VM 내에서 바로 빌드할 수 있습니다.
- **시스템 초기화(init) 시스템**: 백그라운드 서비스 및 프로세스 관리를 위해 `systemd` 및 `init`을 사용합니다.

## 1.1 OCI 컨테이너 및 이미지 호환성
Apple의 `container` 도구는 **[OCI(Open Container Initiative) 규격](https://github.com/opencontainers/image-spec)을 완벽히 준수**합니다:
- **레지스트리 호환성**: Docker Hub, GitHub Container Registry(GHCR), Amazon ECR 등 임의의 표준 OCI 컨테이너 레지스트리로부터 이미지를 다운로드(`pull`)하여 컨테이너 머신을 생성할 수 있습니다.
- **이미지 빌드 및 배포**: `container build` 명령을 사용하여 빌드한 이미지는 완벽한 OCI 호환 이미지입니다. 따라서 빌드한 이미지를 다시 표준 레지스트리에 푸시(`push`)하여 보관하거나 다른 사람들과 공유할 수 있습니다.
- **타 런타임 호환성**: 본 저장소의 `Containerfile`들로 빌드된 이미지는 표준 OCI 규격을 따르기 때문에, macOS의 `container machine`뿐만 아니라 Docker, Podman 등 다른 OCI 호환 런타임에서도 정상적으로 로드하여 실행할 수 있습니다. (단, 시스템 서비스 구동을 위해 `/sbin/init` 실행 및 cgroup 관련 권한이 필요할 수 있습니다.)

## 1.2 주요 용도 및 활용 시나리오
컨테이너 머신은 다음과 같은 개발 시나리오에서 특히 유용합니다:
- **로컬 크로스 플랫폼 개발 및 테스트**: 맥(macOS) 환경에서 선호하는 에디터(VS Code, Cursor, Xcode 등)로 소스 코드를 편집하고, 실제 빌드·컴파일·패키징은 컨테이너 머신 내부의 리눅스 환경에서 바로 수행할 수 있습니다.
- **다양한 리눅스 배포판 테스트**: 동일한 소스 코드를 대상으로 Alpine Linux, Ubuntu 등 여러 배포판 환경에서 정상적으로 빌드 및 실행되는지 가볍고 빠르게 교차 검증할 수 있습니다.
- **백그라운드 리눅스 서비스 테스트**: `systemd`가 동작하므로 데이터베이스(PostgreSQL, MySQL 등), 캐시 서버(Redis), 웹 서버(Nginx, Apache) 등의 백그라운드 리눅스 서비스를 구동하고 로컬 애플리케이션과 원활히 연동하여 테스트할 수 있습니다.
- **가벼운 VM 대체**: VirtualBox, UTM, VMware 등 무거운 하이퍼바이저나 리소스를 많이 차지하는 Docker Desktop 대신, Apple Silicon에 최적화된 초경량 리눅스 커널 기반의 네이티브 VM 환경을 사용함으로써 시스템 리소스를 크게 절약할 수 있습니다.

---

# ⚙️ 2. 시작하기 전에: 시스템 서비스 관리

`container` 도구를 사용해 컨테이너 머신을 생성하고 실행하려면 백그라운드에서 동작하는 시스템 서비스가 실행 상태여야 합니다.

## 2.1 시스템 서비스 상태 확인
서비스가 동작 중인지 `container system status` 명령으로 확인합니다.
```bash
container system status
```
*출력 예시:*
```text
FIELD              VALUE
status             running
appRoot            /Users/ryan/Library/Application Support/com.apple.container/
installRoot        /usr/local/
logRoot            
apiserver.version  container-apiserver version 1.0.0 (build: release, commit: ee848e3)
apiserver.commit   ee848e3ebfd7c73b04dd419683be54fb450b8779
apiserver.build    release
apiserver.appName  container-apiserver
```

## 2.2 시스템 서비스 시작
만약 `status` 항목이 `running`이 아니거나 서비스가 구동되지 않은 상태라면 아래 명령으로 서비스를 실행합니다.
```bash
container system start
```

---

# 🚀 3. 기본 이미지 사용하기 (Alpine Linux 3.24)

별도의 빌드 과정 없이 Docker Hub의 공식 이미지를 사용하여 빠르게 컨테이너 머신을 생성하고 리소스를 튜닝하는 과정입니다.

## 3.1 머신 생성
Docker Hub의 `alpine:3.24` 이미지를 기반으로 `alpine-3`라는 이름의 머신을 생성합니다.
```bash
container machine create alpine:3.24 -n alpine-3
```

## 3.2 머신 상태 및 리소스 확인 (`ls`)
생성된 머신의 IP, 할당된 CPU 코어 수, 메모리 크기, 디스크 사용량 등을 확인합니다.
```bash
container machine ls
```
*출력 예시:*
```text
NAME      CREATED              IP             CPUS  MEMORY  DISK  STATE    DEFAULT
alpine-3  2026-06-11 13:35:30  192.168.64.11  5     16G     75M   running  *
```

## 3.3 리소스 사양 변경 (`set`)
머신의 CPU 코어 수와 메모리 크기를 조정합니다. 설정 변경은 머신을 재시작한 후에 적용됩니다.
```bash
container machine set -n alpine-3 cpus=2 memory=2G
```
*출력 예시:*
```text
Note: Changes will take effect after stopping and restarting 'alpine-3'.
alpine-3
```

## 3.4 설정 변경 사항 확인
```bash
container machine ls
```
*출력 예시 (CPUS 및 MEMORY 변경 적용 완료):*
```text
NAME      CREATED              IP             CPUS  MEMORY  DISK  STATE    DEFAULT
alpine-3  2026-06-11 13:35:30  192.168.64.11  2     2G      75M   running  *
```

## 3.5 머신 정지 (`stop`)
```bash
container machine stop -n alpine-3
```

---

# 🏗️ 4. 맞춤형 이미지 빌드 및 실행 (Ubuntu Resolute)

기본 Docker 이미지(예: Ubuntu)는 경량화를 위해 `systemd`가 제거되고 환경이 축소(minimized)되어 있어 `container machine`에서 정상 동작하지 않거나 기능이 제한됩니다. 
이를 해결하기 위해 `systemd`, `openssh-server`, 필수 네트워크 도구 및 `unminimize` 처리가 적용된 맞춤형 이미지를 빌드하여 사용합니다.

## 4.1 맞춤형 Ubuntu 이미지 빌드
[Containerfile.ubuntu](./Containerfile.ubuntu) 파일을 사용하여 로컬 이미지를 빌드합니다.
```bash
container build -t local/ubuntu:resolute -f Containerfile.ubuntu
```

## 4.2 기본 머신(Default)으로 생성
빌드한 이미지를 바탕으로 `ubuntu-resolute` 머신을 생성하며, `--set-default` 옵션을 주어 기본 머신으로 지정합니다.
```bash
container machine create local/ubuntu:resolute -n ubuntu-resolute --set-default
```

## 4.3 생성 상태 확인
```bash
container machine ls
```

## 4.4 특정 명령어 실행
머신 내부에 직접 접속하지 않고, 외부에서 단발성 명령어를 실행하여 결과를 반환받습니다.
```bash
container machine run -n ubuntu-resolute -- uname -a
```

## 4.5 인터랙티브 셸 접속 (대화형 실행)
머신 내부의 셸 환경으로 진입하여 작업합니다.
```bash
container machine run -n ubuntu-resolute
```

## 4.6 머신 정지 및 삭제
작업이 끝난 후 머신을 정지하고 리소스를 확보하기 위해 삭제합니다.
```bash
# 머신 정지
container machine stop -n ubuntu-resolute

# 머신 삭제
container machine rm -n ubuntu-resolute
```

---

# 🔗 5. 관련 링크
- **Apple `container` 공식 GitHub 저장소**: [https://github.com/apple/container](https://github.com/apple/container)
