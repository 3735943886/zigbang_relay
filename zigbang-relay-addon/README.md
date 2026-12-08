# Zigbang Doorlock Relay

직방 도어락과 직방 서버 사이를 로컬에서 중계하는 relay 입니다. [zigbang_doorlock](https://github.com/3735943886/zigbang_doorlock) 통합과 함께 쓰며, HAOS 에서 권장하는 relay 입니다. HA core 와 별개 컨테이너로 실행되어 HA 재시작·업데이트 중에도 도어락 연결이 유지됩니다.

- **shadow**(기본): 직방 서버를 거치되 서버 장애 때 relay 가 대신 응답.
- **proxy**: 그대로 통과만.
- **decloud**: 직방 서버 없이 relay 만으로 동작.

필요한 것은 공인 인증서(Let's Encrypt add-on 등)와 모드 선택뿐입니다. relay 규칙은 add-on 에 들어 있습니다. 설정은 문서(DOCS) 탭을 보세요.
