# platmon

**Jetson, Raspberry Pi 같은 Linux 보드부터 Windows 11 PC까지. 장치의 상태를 가볍게 확인하세요.**

platmon은 장치의 시스템 정보를 수집해 터미널, 웹 대시보드, 트레이, HTTP API로 제공합니다. 한 대의 상태를 확인할 때는 platmon을, 여러 장치를 한곳에서 살펴볼 때는 platmon-hub를 사용하세요.

[platmon 시작하기](https://github.com/platmon/platmon/blob/main/docs/guides/getting-started.md) · [GitHub에서 보기](https://github.com/platmon/platmon)

## 장치에 필요한 모니터링

CPU와 메모리, 네트워크와 디스크 I/O는 물론, 하드웨어가 제공하는 GPU/NPU, 온도, 전력, 팬, 배터리와 Wi-Fi 정보를 확인할 수 있습니다. 지원하지 않는 항목은 사용할 수 없는 상태로 표시합니다.

- **터미널과 웹에서 같은 데이터 확인.** 백그라운드 서비스가 수집한 결과를 여러 화면에서 읽습니다.
- **간결한 실행 환경.** 서비스와 `platmon` 터미널 명령은 정적 네이티브 바이너리입니다. 장치에 Python, pip, Node, 데이터베이스가 필요 없습니다.
- **최근 변화와 상세 데이터 확인.** 메모리 기반 추세와 제한된 기간의 발행 기록 조회를 제공합니다.
- **환경에 맞는 설치.** APT 저장소의 Debian 패키지, Windows 11 설치 파일, RPM 패키지, 소스 설치, 로컬 Docker 이미지 빌드를 지원합니다.

## 여러 장치는 platmon-hub로

platmon-hub는 독립적으로 실행되는 Agent의 정보를 모아 여러 장치의 상태를 한 화면에서 보여줍니다. Windows 또는 Linux에서 실행하고, 필요에 따라 SQLite 기록, 내부 경보, 데이터 내보내기를 사용할 수 있습니다.

각 장치는 자신의 데이터를 수집하고, Hub는 그 결과를 읽습니다. Hub가 중단되어도 Agent의 수집은 계속됩니다. Agent 설치와 원격 제어는 Hub의 역할에 포함되지 않습니다.

| | platmon | platmon-hub |
| --- | --- | --- |
| 역할 | 한 장치의 시스템 정보 수집과 표시 | 여러 Agent의 상태 조회와 집계 |
| 실행 환경 | Linux 장치, Windows 11 PC | Windows 또는 Linux |
| 주요 인터페이스 | 터미널, 웹 대시보드, 트레이, HTTP API | 웹 대시보드, HTTP API |
| 기록 | 메모리 기반 추세와 발행 기록 | 선택적 SQLite 기록과 데이터 내보내기 |

[Hub 시작하기](https://github.com/platmon/platmon-hub/blob/main/docs/guides/quick-start.md) · [Hub GitHub](https://github.com/platmon/platmon-hub)

## 숫자와 함께 상태를 전달합니다

측정값이 0인 경우와 측정할 수 없는 경우를 구분합니다. 오래된 값은 현재 값처럼 취급하지 않고, 데이터의 나이와 수집 상태를 함께 제공합니다. 기록에서 누락된 구간을 임의의 0으로 채우지 않습니다.

가벼운 모니터링을 목표로 수집 비용을 측정하고, 결과와 측정 조건을 공개합니다. 실제 비용과 사용 가능한 센서는 장치 및 설정에 따라 달라집니다.

[설계 문서](https://github.com/platmon/platmon/blob/main/docs/development/architecture.md) · [성능 측정 기록](https://github.com/platmon/platmon/blob/main/docs/performance/README.md)

## 설치

Agent는 서명된 APT 저장소에서 설치합니다. Jetson과 Raspberry Pi OS를 포함한 Ubuntu, Debian 계열의 amd64, arm64, armhf에서 사용하며, systemd가 필요합니다. 웹 화면, `platmon` 명령, 트레이는 `platmon-frontend` 패키지로 함께 설치됩니다. `apt update` 전에 키 지문이 `6D42 C14A BFB9 412F 34BA 4BEF F38B 9BB5 26A3 B0C6`인지 확인하세요. 명령은 [설치](https://platmon.github.io/install/) 페이지에 있습니다. `sudo apt update && sudo apt upgrade`로 업데이트하고(1.7.0–1.10.0의 `platmon-cli`가 있으면 먼저 `sudo apt install platmon-frontend`를 한 번 실행), `sudo apt install platmon=<버전>`으로 이전 버전으로 되돌릴 수 있습니다.

Hub는 PyPI에서 설치합니다. Python 3.9 이상과 pipx가 필요합니다.

```sh
pipx install platmon-hub
platmon-hub --version
```

`pipx upgrade platmon-hub`로 업데이트합니다. 서비스 실행과 기록을 유지하는 업그레이드는 [설치와 운영](https://github.com/platmon/platmon-hub/blob/main/docs/guides/operations.md) 안내를 따르세요.

## 시작하기

1. 모니터링할 장치에 [platmon을 설치](https://github.com/platmon/platmon/blob/main/docs/guides/getting-started.md)합니다.
2. 터미널에서 `platmon`을 실행하거나 장치의 브라우저로 `http://127.0.0.1:9797`에 접속합니다.
3. 여러 장치를 함께 보려면 [platmon-hub를 실행하고 Agent를 등록](https://github.com/platmon/platmon-hub/blob/main/docs/guides/setup.md)합니다.

Agent의 HTTP 서비스는 1.13.0부터 기본적으로 장치 자신에게만(`127.0.0.1:9797`) 응답합니다. 다른 컴퓨터의 Hub나 브라우저에서 읽으려면 장치에서 `sudo platmon set hub <그 컴퓨터의 주소>`를 실행합니다. 인증은 없으므로 신뢰하는 컴퓨터만 허용하세요. Hub는 기본적으로 `127.0.0.1:9787`에서 시작합니다.

## 문서와 소스

- **platmon:** [문서](https://github.com/platmon/platmon/blob/main/docs/README.md) · [소스 코드](https://github.com/platmon/platmon) · [릴리스](https://github.com/platmon/platmon/releases)
- **platmon-hub:** [문서](https://github.com/platmon/platmon-hub/blob/main/docs/README.md) · [소스 코드](https://github.com/platmon/platmon-hub) · [이슈](https://github.com/platmon/platmon-hub/issues)

두 프로젝트의 소스 코드는 Apache-2.0 라이선스로 공개됩니다.
