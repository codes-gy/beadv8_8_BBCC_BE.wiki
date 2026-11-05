도메인 사이 이벤트를 Kafka로 주고받을 때 지키는 규칙이다. 처음이면 "먼저 읽기"부터.

### 먼저 읽기

- **[원칙](Kafka-Principles)** · 팀 규칙과 도메인 자율을 가르는 기준 하나
- **[팀 규칙](Kafka-Team-Rules)** · 토픽 · 키 · 메시지 모양처럼 꼭 지킬 것
- **[토픽 목록](Kafka-Topics)** · 도메인별 토픽 · 이벤트와 받는 곳

### 만들 때

- **[코드 배치](Kafka-Code-Layout)** · 보내는 코드와 받는 코드를 어디에 두는지
- **[도메인 자율](Kafka-Domain-Autonomy)** · 재시도 · 중복 처리 같은 권장값과 주의점
- **[옮기는 순서](Kafka-Migration)** · Spring 이벤트에서 Kafka로 옮기는 단계

### 참고

- **[미정](Kafka-Open-Questions)** · 아직 정하지 않은 것
- **[팀 합의 후 반영한 것](Kafka-Appendix)** · 논의 끝에 규칙에 더한 것

<sub>원본 `docs/kafka/README.md` @ `preview`</sub>
