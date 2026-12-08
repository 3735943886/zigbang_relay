# 설정

## 1. 설치

HA → 설정 → 앱(애드온) → 앱 스토어 → 우측 상단 ⋮ → 저장소 → `https://github.com/3735943886/zigbang_relay` 추가 → "Zigbang Doorlock Relay" 설치.

relay 규칙은 add-on 에 들어 있어 따로 복사할 필요가 없습니다. add-on 을 업데이트하면 규칙도 같이 바뀝니다.

## 2. 인증서

도어락은 공인 CA 인증서만 받습니다(자체서명 거부, 호스트명도 검사). **Let's Encrypt add-on**(또는 DuckDNS add-on 등)을 같이 쓰면 인증서가 `/ssl/fullchain.pem`, `/ssl/privkey.pem` 에 생기고, 이 add-on 은 기본값으로 그 파일을 읽습니다. 인증서가 갱신되면 재시작 없이 반영됩니다.

다른 파일명을 쓰면 구성 탭의 `certfile`/`keyfile` 을 바꿉니다. 상대경로는 `/ssl` 기준이고, `/data/...` 처럼 절대경로도 됩니다.

## 3. 구성

구성 탭에서 고를 것은 **relay 모드** 하나뿐입니다.

| 모드 | 동작 |
|---|---|
| `shadow` (기본, 권장) | 직방 서버를 거치되, 서버 장애 때 relay 가 도어락에 대신 응답 |
| `proxy` | 그대로 통과만(관찰) |
| `decloud` | 직방 서버 없이 relay 만으로 동작. 직방 앱은 못 씀 |

포트(MQTTS 18883, UDP 5683), 직방 서버 주소, 규칙, 저장 경로는 자동으로 정해집니다. host 쪽 포트를 바꾸려면 "네트워크" 섹션에서 바꿉니다(도어락 프로비저닝 때 넣은 포트와 같아야 함).

선택 항목:

- `observer_user`/`observer_pass`: 9883 관찰자 인증. 9883 은 기본적으로 HA 내부망에만 열려 있어 보통 필요 없습니다.
- `rules_dir`: 직접 고친 규칙을 쓸 때만 `/data` 아래 디렉터리를 지정합니다. 비우면 add-on 에 들어 있는 규칙을 씁니다. 지정하면 업데이트 때 규칙 버전을 직접 맞춰야 합니다.

시작 후 로그 탭에서 `relay 시작 — routes=2 ...`(decloud 는 `routes=1`)를 확인합니다.

## 4. zigbang_doorlock 통합에 연결

[zigbang_doorlock](https://github.com/3735943886/zigbang_doorlock) 통합을 추가할 때 relay 방식으로 **"외부"**를 고르면, 이 add-on 이 설치돼 있을 때 호스트가 자동으로 채워집니다(add-on 호스트명, 예: `e6fe778a-zigbang-relay`). 포트는 `9883`. 관찰자 인증을 켰을 때만 사용자명/비밀번호를 넣습니다.

통합의 "내장 relay"에서 이 add-on 으로 옮길 땐 둘이 같은 포트(18883/5683)를 쓰므로, 통합 옵션에서 먼저 "외부"로 저장(내장 relay 가 내려가 포트가 빔)한 뒤 이 add-on 을 시작하세요. 도메인·인증서·포트가 같으면 도어락 재프로비저닝은 필요 없습니다. 통합의 "relay 연결" 센서로 도어락이 다시 붙었는지 확인합니다.

## 0.1.13 이하에서 업데이트

구성 형식이 바뀌었습니다. 예전 항목(`route`, `rules_file`, `cert_file` 등)은 무시되고 새 기본값으로 시작합니다.

- 모드 기본값은 `shadow` 입니다. `proxy` 나 `decloud` 를 쓰고 있었다면 구성 탭에서 다시 고르세요.
- 인증서를 `/ssl/fullchain.pem`, `/ssl/privkey.pem` 이 아닌 곳에 두었다면 `certfile`/`keyfile` 을 다시 넣으세요.
- `/data/rules/` 는 더 이상 쓰지 않으니 지워도 됩니다(직접 고친 규칙이면 `rules_dir: /data/rules` 로 지정).

## 이미지 (관리자용)

HA 가 이 add-on 을 빌드하지 않고 `config.yaml` 의 `image:`(Docker Hub `3735943886/zigbang-relay`)를 pull 합니다. relay 저장소의 `v*` 태그 푸시 때 CI 가 멀티아치(amd64/arm64/armv7/armv6) 이미지를 올리고, 이미지에는 relay 바이너리와 같은 버전의 규칙(`/rules`)이 들어갑니다. 버전을 올릴 땐 `config.yaml` 의 `version` 과 git tag(`vX.Y.Z`)를 같게 합니다.
