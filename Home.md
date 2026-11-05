Kidly 팀 문서. 원본은 레포의 `docs/`이고, develop에 머지되면 GitHub 위키에도 올라간다.

- [기획서](Planning-Proposal): 범위 · 일정 · 정책
- [API 목록](API): 도메인별 API와 권한
- [Kafka 이벤트 규칙](Kafka-Events): 이벤트 형식과 토픽

## 고칠 때

- 레포의 `docs/`를 PR로 고친다. 위키에서 고친 내용은 다음 동기화 때 덮어쓰인다
- API · 이벤트를 바꾸는 PR에서 해당 문서도 같이 고친다(이벤트는 받는 곳 칸까지). 기획서 PR은 팀원 전체가 리뷰한다
- 문서만 고칠 때는 `docs:` 커밋으로 올린다. 그림은 문서 옆 `images/`에 둔다
- 파일 이름에 날짜 · 판 번호를 붙이지 않는다. 이전 내용은 `git log -p <파일>`로 본다

<sub>원본 `docs/README.md` @ `3c2cb27`</sub>
