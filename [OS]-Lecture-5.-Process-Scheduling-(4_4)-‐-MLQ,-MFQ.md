[유튜브링크](https://www.youtube.com/watch?v=actKUqea6Xc)

---
진구

큐를 여러개로 나누는 아이디어

멀티레벨큐
- 중요한건 빠르게 처리
  - 중요한게 계속 있으면 밑에는 싹 아웃..?
- 덜 중요한건 스타베이션일 수도

멀티레벨 피드백 큐
- 큐간 왔다갔다 가능
  - IO 는 잘 올려 보내준다
  - 오래 기다린 애들 올려보내준다


---
세영

[Lecture 5 - Process Scheduling (4/4)](https://yy0867.notion.site/Process-Scheduling-4-4-191ed1a174074cabb5452a43d34ab504?pvs=4)

# MLQ (Multi-Level Queue)

- 작업 별 별도의 ready queue를 가짐
- 각각의 queue는 적절한 스케줄링 기법을 사용
    - queue 사이에는 우선순위 기반 스케줄링 사용
- 장점:
    - 우선순위가 높은 큐는 빠른 응답시간
- 단점:
    - 우선순위가 낮은 큐는 Starvation 현상 발생 가능
    - 여러개의 큐를 관리해야 해서 오버헤드 발생

# MFQ (Multi-level Feedback Queue)

- 큐 간의 이동이 허용된 MLQ
- 프로세서 사용 패턴을 활용해서 프로세스의 우선 순위를 조정
- Dynamic priority, Preemptive
- 단점:
    - 설계, 구현이 복잡
    - 스케줄링 오버헤드
    - Starvation 발생
- 변형:
    - I/O Bounded 프로세스를 상위 우선순위로 올려줌
    - Aging으로 starvation 방지

---
진성