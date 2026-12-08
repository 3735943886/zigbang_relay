# zigbang_relay

직방(삼성SDS) 도어락 de-cloud 도구 배포 저장소입니다.

## 바이너리

[Releases](../../releases)에서 빌드된 바이너리를 받을 수 있습니다.

- **`provision`** — 도어락 최초 등록(SoftAP 커미셔닝)용 CLI. `linux-amd64` / `linux-arm64` /
  `linux-i686`(iSH 등 32비트 x86 환경용) / `windows-amd64` / `macos-amd64`(Intel) /
  `macos-arm64`(Apple Silicon).
- **`relay`** — 도어락↔클라우드 사이를 중계하는 상시 데몬. `linux-amd64` / `linux-arm64`.
  Docker container, Home Assistant App, 또는 직접 실행 중 원하는 방법으로 선택 가능.
  [zigbang_doorlock](https://github.com/3735943886/zigbang_doorlock) 통합은 이 relay에 "외부" 방식으로
  붙습니다(통합이 HA 안에서 직접 띄우는 "내장" 방식도 있음 — PyPI [`zigbang-relay`](https://pypi.org/project/zigbang-relay/)).

각 릴리즈 태그의 Assets에서 자신의 아키텍처에 맞는 파일을 받으면 됩니다.

## Docker Container

Docker 이미지: [3735943886/zigbang-relay](https://hub.docker.com/repository/docker/3735943886/zigbang-relay)

## Home Assistant App(Add-on)

[![이 저장소를 HA에 추가](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2F3735943886%2Fzigbang_relay)

위 버튼을 누르면 내 HA에서 저장소 추가 창이 바로 열립니다(→ "Zigbang Doorlock Relay" 설치).
수동으로 추가하려면 HA → 설정 → 앱 → 앱 스토어 → 우측 상단 ⋮ → 저장소
→ 이 저장소 URL(`https://github.com/3735943886/zigbang_relay`) 추가 → "Zigbang Doorlock Relay"
설치. 설정법은 [`zigbang-relay-addon/DOCS.md`](zigbang-relay-addon/DOCS.md) 참조.

HAOS에서 zigbang_doorlock 통합과 함께 쓰는 relay로 권장합니다. HA core와 별개 컨테이너로 실행되어
HA 재시작·업데이트 중에도 도어락 연결이 유지됩니다.

