# Changelog

## 0.1.19

- provision: **구형 CoAP 도어락 주입 기본을 평문 `coap://` 로** 변경 — 이제 CoAP 경로(핸드셰이크 `1.0.0`)
  기본 주입은 `coap://주소:5683`(평문)입니다. relay 가 이 포트에서 평문 CoAP 를 바로 받습니다. 등록이
  거부(result≠200)되면 같은 페어링 세션에서 `coaps://주소:5684`(DTLS)로 한 번 자동 폴백합니다.
  `--coap-url coaps://주소` 를 명시하면 예전처럼 DTLS(5684)로 넣습니다(포트는 스킴에 맞춰 자동: `coap://`=5683,
  `coaps://`=5684, `--coap-port` 로 덮어쓰기 가능). 핸드셰이크가 `2.x` 인 도어락(MQTT)은 변화 없음.
- relay: **평문 CoAP 경로(`coap-plain`) 추가** — 옵션 `coap` 을 켠 decloud 에서 5683/udp 로 평문 CoAP 를
  받아 해석하고 ACK 합니다(DTLS 없이 붙는 도어락용). 같은 포트로 DTLS 접속이 오면 관측 로그를 남깁니다.
  켜지 않으면 relay 동작은 0.1.18 과 같습니다.

## 0.1.18

- provision: **구형 CoAP 도어락 주입 수정** — 핸드셰이크가 `1.0.0` 인 도어락은 MQTT 가 아니라 CoAP-over-DTLS
  (`coaps://주소:5684`)로 접속합니다(공식 앱도 이 경로엔 `coaps://` 주소와 5684 를 넣음). 지금까지는 이 경로에도
  MQTTS 주소·포트(예 18883)를 그대로 넣어 도어락이 relay 에 붙지 못했습니다. 이제 이 경로에선 `coaps://` 주소와
  CoAP 포트를 넣습니다. `--coap-url`(맨 호스트만 줘도 `coaps://` 자동) / `--coap-port`(기본 5684) 로 지정할 수 있고,
  안 주면 `--service-url` 의 호스트를 그대로 씁니다. 핸드셰이크가 `2.x` 인 도어락(MQTT)은 변화 없음.
- relay: **구형 CoAP 도어락용 UDP 경로(실험, 기본 꺼짐)** — 옵션 `coap` 을 켜면 5684/udp 를 엽니다. 아직은 관측
  전용입니다: shadow/proxy 는 직방 CoAP 서버로 그대로 통과시키며 DTLS 접속(ClientHello)을 로그로 남기고,
  decloud 는 응답하지 못합니다(도어락의 DTLS 방식이 확인되면 로컬 처리를 추가할 예정). 켜지 않으면 relay 동작은
  0.1.17 과 같습니다.

## 0.1.17

- relay 동작 변경 없음(이번 릴리스도 커미셔닝 도구 provision 수정).
- provision: **레거시 TLS 자동 전환** — 일부 도어락 펌웨어의 SoftAP 는 RSA 키교환 CBC 암호군
  (`TLS_RSA_WITH_AES_128_CBC_SHA`)만 받습니다(0.1.16 TLS 프로브로 확인: ECDHE 를 제안하면 `illegal_parameter` 로 거부).
  도어락이 기존 TLS 를 거부하면 다음 재시도에서 이 암호군 전용 경로로 자동 전환해 등록을 계속합니다. 추가 옵션은 필요
  없습니다. 공식 앱도 이런 도어락과는 같은 암호군으로 연결합니다.
- provision: 두 경로가 모두 거부될 때만 TLS 프로브를 한 번 돌려 원인을 로그에 남깁니다.

## 0.1.16

- relay 동작 변경 없음(이번 릴리스도 커미셔닝 도구 provision 수정).
- provision: 도어락이 TLS 를 거부(`illegal_parameter` 등)하면 **TLS 프로브**가 한 번 자동 실행됩니다. ClientHello 를
  13가지로 바꿔 보내(암호군·확장·서명알고리즘을 하나씩 바꾸고, 레거시 제안과 공식 Android 앱 재현 포함) 도어락이
  어떤 것을 받아주는지 로그에 남기고 결론을 한 줄로 적습니다. 핸드셰이크를 끝까지 하지 않으므로 도어락 상태는
  바뀌지 않습니다.
- provision: `--tls-probe` — 로그인·등록 없이 SoftAP 접속을 기다렸다가 프로브만 하고 끝냅니다.
- 0.1.15 의 "곡선 순서가 유력 원인"은 틀린 것으로 확인됐습니다(그 이전 빌드도 같은 도어락에서 똑같이 실패).
  원인 확정은 프로브 결과로 합니다.

## 0.1.15

- relay 동작 변경 없음(이번 릴리스는 커미셔닝 도구 provision 수정).
- provision: 도어락 SoftAP 와의 TLS 를 **TLS1.2 전용**으로 제안(1.3 암호군·확장 제외)하고, 키교환 곡선
  순서를 예전 그대로(x25519, secp256r1, secp384r1) 고정 — 0.1.13·0.1.14 배포본은 빌드에 쓰인 rustls 0.23.48 이
  secp384r1 을 맨 앞에 두면서 도어락이 `illegal_parameter` 로 연결을 거부하는 문제가 있었음(유력 원인).
- provision: TLS 실패 시 로그에 상세 진단(버전·rustls 버전·주고받은 ClientHello/ServerHello/Alert 해석·원시
  hex·"어느 단계에서 누가 끊었나" 판정)을 남김.

## 0.1.14

- **설치 단순화**: 구성 탭에서 relay 모드(`shadow`/`proxy`/`decloud`)만 고르면 됩니다. 포트, 직방 서버 주소, 저장 경로는 relay 가 채웁니다. 인증서는 HA 관례대로 `certfile`/`keyfile`(`/ssl` 기준, 기본 `fullchain.pem`/`privkey.pem`).
- **규칙 자동 설치**: relay 규칙을 이미지에 넣었습니다(`/rules`). 더 이상 `/data/rules/` 로 복사할 필요가 없고, add-on 을 업데이트하면 규칙도 relay 와 같은 버전으로 바뀝니다. 직접 고친 규칙은 `rules_dir` 로 지정할 수 있습니다.
- add-on 아이콘·로고와 구성 항목 설명(한국어/영어)을 추가했습니다.
- zigbang_doorlock 통합(0.5.2+)이 "외부" relay 설정 때 이 add-on 의 호스트명을 자동으로 채웁니다.
- **업데이트 시 주의**: 예전 구성 항목은 무시되고 기본값(`shadow`, `/ssl/fullchain.pem`·`/ssl/privkey.pem`)으로 시작합니다. 다른 모드나 인증서 경로를 쓰고 있었다면 구성 탭에서 다시 설정하세요. `/data/rules/` 는 지워도 됩니다. Docker·systemd 배포의 `relay.toml` 은 그대로 동작합니다(원하면 `rules_file = "/rules"` 로 이미지 규칙 사용).

## 0.1.13

- **내부 구조 개편(동작 동일)**: relay 의 프로토콜·세션·규칙 판단을 I/O 없는 코어(`zigbang-core`)로 분리하고
  시간·난수를 호스트가 주입. 같은 코어를 wasm 으로도 빌드(Homey 등 Node 호스트용). 테스트·실기(shadow)에서
  기존과 같은 동작 확인.
- 소소한 차이: 핫리로드로 새로 추가된 `on_tick` 규칙 파일은 즉시가 아니라 한 주기 뒤 첫 발화, 관찰자 재생의
  retain/세션 순서가 정렬순, 업스트림 끊김 경고 문구 통일, 대상 미연결 주입은 warn 한 줄.

## 0.1.12

- **보안 fix(shadow/decloud)**: 관찰자 로컬주입(예: zigbang_doorlock 의 HA 키 등록/“HA 키 초기화”)은 replay
  처리를 안 거쳐서, 주입 420 으로 지운 e-key 가 replay 에 남아 장애 후 부트스트랩 때 **옛 토큰이 재등록**될 수
  있었음. 이제 주입도 클라우드 push 와 똑같이 `on_cloud_push` 로 replay 저장/삭제(decloud 에선 주입 등록한
  e-key 가 부트스트랩 때 복원됨). 열림(407) 등은 기존처럼 저장 안 함.

## 0.1.11

- **보안 fix(shadow/decloud)**: 기본 규칙이 비밀번호(NUM) 키 등록(func 408)까지 replay 에 저장 — 평문
  비밀번호가 `replay_store` 에 남고, 앱에서 그 키를 지워도 replay 엔 그대로라 장애 후 락 재접속 부트스트랩
  때 **지운 키가 다시 등록**될 수 있었음. 이제 replay 는 클라우드가 재접속마다 다시 보내주는 폰 e-key(이름
  있는 NFC 408)만 저장하고, 삭제(토큰 420 / 슬롯 410)가 오면 그 항목을 지움. replay 키가
  `keysync/NFC/<이름>` → `keysync/NFC/<pin 토큰>` 으로 바뀜 — 기존 shadow/decloud 사용자는 `replay_store`
  파일을 지우고 시작할 것(다음 키싱크 때 다시 채워짐).
- rules: `on_cloud_push(msg, topic, ctx)` 3-인자(2-인자 호환) + 리턴 `#{record, forget}` 지원 —
  replay 삭제를 규칙에서 선언 가능(core 는 프로토콜 중립 유지).

## 0.1.10

- **보안 fix(shadow/decloud)**: 기본 규칙 `on_cloud_push`가 msgCode `MSGBA0300001`이면 전부 replay
  저장했는데, 이 코드로는 크리덴셜 등록(func 408)뿐 아니라 **원격 열림(407)·삭제(420)·402·508**도 옴.
  pinName이 없는 이것들이 `keysync//` 한 슬롯을 덮어써서, 마지막이 407이면 장애 후 락 재접속 부트스트랩
  때 relay가 **열림 명령을 재생**할 수 있었음. 이제 이름 있는 func 408만 저장. proxy 모드(기본값)는
  정책 규칙이 꺼져 있어 영향 없음. 기존 shadow/decloud 사용자는 `replay_store` 파일에서 `keysync//`
  로 끝나는 키를 지울 것.
- relay core 범용화: 기기 식별(clientId 해석)·dedup 키·토큰 기억·관찰자 retain(dataBus)·주입 대상을
  Rust 하드코딩에서 rules 훅(`identify`/`correlation_id`/`learn`/`retain_key`/`retain_merge`/
  `inject_target`/`decode`)으로 이전 — 직방 동작은 `99-default.rhai`가 그대로 재현. 다른 도어락은
  core 수정 없이 규칙 파일 추가로 지원(비-JSON payload, `payload` 원문 응답 포함). README §3.
- proxy 모드도 같은 `rules/`를 로드하되 정책 훅은 끔(프로토콜 훅만) — 커스텀 규칙의 기기 식별이
  proxy에서도 적용됨. 타이머(`on_tick`)는 이제 정책 모드 세션에만 감(이전엔 proxy 세션에도 감).
- 호환: `on_local_inject(msg, topic, ctx)` 3-인자 추가(2-인자도 호출됨). 단, 예전엔 relay가 주입 메시지의
  `msg.authToken`을 클라우드 토큰으로 몰래 덮어써줬는데 이제 안 함 — 커스텀 2-인자 규칙이 이 값을 썼다면
  `ctx.cloudAuthToken`(기본 규칙의 `learn`이 채움)으로 바꿀 것.
- **breaking(관찰자 API)**: 세션 이벤트(`relay/session/<id>`) payload의 기기 id 필드가 `tpId` → `device`
  (`{"device","online","peer","at"}`). zigbang_doorlock 통합은 `device`→`tpId`→토픽 순으로 읽는 버전부터
  호환 — **"외부" 연결(add-on/Docker/systemd) 사용자는 통합을 먼저 업데이트**할 것(구버전 통합은 "relay
  연결" 센서가 갱신 안 됨). 통합 내장 relay는 버전 고정이라 무관. 직접 구독하는 스크립트도 `device`로.

## 0.1.9

- add-on: 지원 중단 철회. HAOS에서는 HA core와 별개로 실행되는 이 add-on에 zigbang_doorlock 통합을
  "외부" 방식으로 연결하는 것을 권장(DOCS §6). 통합의 내장 relay는 HA와 함께 시작·종료됨.
- fix: `upstream_insecure = false`가 신뢰 루트 없이(빈 RootCertStore) 접속해서 어떤 업스트림에도 붙지
  못하던 문제 — 이제 공인CA(webpki-roots)로 정상 검증. 기본값(true, 검증 안 함)은 그대로. 참고로 직방
  클라우드(`*.homeiot.zigbang-iot.com`) 인증서가 2026-07-27 만료된 채 서빙 중이라 false면 현재 접속
  실패(업스트림 장애로 보고 Local로 동작).

## 0.1.8

- relay: 락 세션 접속/종료를 관찰자(9883)에 이벤트로 알림 — `relay/session/<tpId>`
  `{"tpId","online","peer","at"}`. 관찰자가 구독하는 순간엔 접속중 목록 스냅샷 `relay/sessions`
  `{"online":[...]}`(비어있어도 보냄)과 락별 상세를 재생. 같은 락이 재접속한 뒤 옛 세션이 늦게 끝나도
  offline은 안 보냄. zigbang_doorlock 통합의 "relay 연결" 센서가 이걸 씀.

## 0.1.7

- fix(add-on): 구성 탭 설정(`/data/options.json`)을 안 읽고 `relay.toml`을 찾다가 기동 실패하던
  문제 — 이미지 기본 CMD를 없애고, 인자 없이 뜨면 `/data/options.json`이 있을 때 자동으로 읽음
  (없으면 기존처럼 `relay.toml`). (#1)
  **주의**: 우회로 `/data/relay.toml`을 직접 만들어 쓰던 경우, 업데이트 후엔 구성 탭 값이 우선
  적용되므로 그 내용을 구성 탭으로 옮긴 뒤 업데이트할 것.
- fix(add-on): 이미지가 UID 10001로 돌아서 `/data` 아래 `logs/`·`state/` 생성 실패 + Let's Encrypt
  add-on의 `/ssl/privkey.pem`(root 600)을 못 읽던 문제 — 이미지 기본 유저를 root로 변경(HA add-on
  관례). 일반 Docker는 `--user $(id -u):$(id -g)`로 비root 실행 권장(기존 안내 그대로). (#1)
- docs: DOCS §2 rules 경로를 실제 위치(`docker/rules/`)로 수정. (#1)

## 0.1.6

- fix: `cert_file`/`cert_key`가 없을 때 자체서명 인증서를 만들어 그 경로에 써버리던 동작 제거 —
  하나만 있을 때(예: 공유경로 `/ssl`에 개인키만 있음) 남은 파일까지 덮어쓰는 문제가 있었음. 이제
  인증서가 없으면 에러로 기동 실패. 랩/테스트용 자체서명이 필요하면 `cert_self_signed = true`
  (그때도 둘 다 없을 때만 생성, 하나라도 있으면 절대 덮어쓰지 않음).
- fix: 18883/5683/9883 포트 bind 실패 등으로 listener가 죽어도 프로세스는 FAIL 로그만 남기고
  반쪽 상태로 계속 떠있던 문제 — 이제 에러로 종료해서 Docker `--restart`/add-on/HA 내장 relay가
  재기동함.
- 배포: relay 바이너리를 PyPI 패키지 `zigbang-relay`(Linux x86_64/aarch64 wheel)로도 배포 —
  HA 커스텀 컴포넌트 zigbang_doorlock의 "내장 relay" 모드용.

## 0.1.5

- add-on: armv7·armhf(armv6) 아키텍처 지원 추가(라즈베리파이2/3/4 32비트, 라즈베리파이1/Zero 등
  구형 보드 포함) — 이제 amd64/aarch64/armv7/armhf 4종.
- fix: 9883 관찰자의 retain 캐시(신규 구독시 "마지막 상태" 즉시 재생)가 이전엔 최근 payload를
  통째로 덮어써서, 도어락의 25분 주기 상태 풀덤프 뒤에 짧은 델타 하나만 와도 신규 구독자가
  firmInfo/wifiStrength 같은 필드를 못 보는 문제가 있었음 — 이제 필드단위로 병합해서 유지됨.
- add-on: 9883 관찰자에 선택적 id/pass 인증 추가(`observer_user`/`observer_pass`, 둘 다
  설정해야 활성화) — 9883을 host로 노출하는 경우를 위한 것으로, 기본은 예전처럼 무인증.

## 0.1.4

- relay: 도어락 여러 대 동시접속 지원 — 세션 상태(원격주입 대상, on_tick 타이머, replay 저장소)가
  전부 tpId(락 고유id)로 스코핑됨. 락 1대 배포엔 동작 변화 없음.
- fix: 락이 여러 대일 때 서로의 remote-unlock 명령주입/재시작 타이밍이 뒤섞이던 레이스, 그리고
  한 락의 keysync/credential replay가 다른 락에 잘못 재생되던 문제를 해결.

## 0.1.3

- **[breaking]** 규칙파일이 `rules.json`(선언적 JSON)에서 `rules/*.rhai`([Rhai](https://rhai.rs)
  스크립트) 디렉터리로 전면 교체됨 — 기존 `rules.json` 쓰던 사용자는 `/data/rules/` 로
  마이그레이션 필요(DOCS.md §2). 각 파일이 `on_message`/`on_cloud_push`/`on_local_inject`/
  `on_session_start`/`on_tick` 중 필요한 것만 정의.
- relay: `on_tick` 타이머 트리거 추가 — 클라우드 메시지 없이도 relay 자체적으로 주기적인
  자가생성 패킷을 락에 보낼 수 있음(완전 de-cloud 확장 대비, 파일별 독립 간격).

## 0.1.2

- add-on: HA 표준 `/ssl` 공유경로 사용(Let's Encrypt add-on 연동, cert 수동배치 대체).
- provision: 로그인 경로에서도 de-cloud 브로커 도메인을 항상 물어봄(엔터=정식클라우드 유지).
- ci: provision에 macOS(amd64/arm64) 빌드 추가, windows 릴리즈를 zip으로 패키징.

## 0.1.1

- rules.json `on_local_inject`: 관찰자 로컬 언락 주입시 클라우드로 이력 미러링(공식앱 히스토리 보정).
- provision/relay 바이너리 릴리즈 워크플로 추가(별도 공개 저장소 `zigbang_relay`).

## 0.1.0

- 최초 add-on 패키징. proxy/shadow/decloud 3모드, `/data` 단일 레이아웃(systemd/Docker 배포와 공유).
