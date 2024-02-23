[유튜브 링크](https://youtu.be/keY9Wi7scEs?si=GUh06-rs2r6aMTyh)
---
진구

Burst time 예측이 중요한 알고리즘들

SRTN은 빨리 끝날 수록, 오래 기다렸을 수록 빨리 시켜 줌

---
세영

[Lecture 5 - Process Scheduling (3/4)](https://yy0867.notion.site/Process-Scheduling-3-4-5f8ce588d1134f55bbe1a2f393aecfeb?pvs=4)


알고리즘 | 선점/비선점 | 원리 | 장점 | 단점 | 시스템
-- | -- | -- | -- | -- | --
FCFS | 비선점 | 큐에 등록된 순서대로 처리 | 스케줄링 오버헤드가 적기 때문에 자원을 효율적으로 사용 가능 | 긴 평균 응답 시간, Convoy effet | Batch 👍, Interactive 👎
RR | 선점 | 큐에 등록된 순서대로 처리하되, 자원 사용 제한 시간이 지나면 다시 큐의 마지막으로 들어감 | 자원 사용 제한 시간이 있기 때문에 자원의 독점을 방지 가능 | 자주 프로세스를 교체해야 하므로 Context switch overhead 증가 | Interactive, Time-sharing 👍
SPN (SJF) - Shortest Process Next (Shortest Job First) | 비선점 | Burst time이 가장 작은 프로세스를 먼저 처리 | 평균 대기시간 최소화, 프로세스 수 최소화 (메모리 절약 → 시스템 효율 향상), 빠른 응답 시간 | BT가 긴 프로세스는 무한 대기 (Starvation → Aging으로 해결), 실행 시간 예측 기법 필요 | 비현실적
SRTN (Shortest Remaining Time Next) | 선점 | 잔여 실행 시간이 더 적은 프로세스가 Ready되면 프로세서 선점 | SJF 장점 극대화 | BT 예측 필요, 잔여 실행을 계속 추적, Context switching overhead, 실행 시간 예측 기법 필요 | 비현실적
HRRN (High Response Ratio Next) | 비선점 | SPN + Aging | SJF + 프로세스 대기 시간을 고려, Response Ratio = (WT + BT) / BT | 실행 시간 예측 기법 필요 |  


<hr>
<ul>
<li>FCFS, RR ⇒ 공평성 중시</li>
<li>SJF, SRTN, HRRN ⇒ 효율성 중시
<ul>
<li>실행 시간 예측 부하로 인해 정확도 떨어짐</li>
<li>이를 해결하기 위해 <code>MLQ(Multi-Level Queue)</code> / <code>MFQ (Multi-level Feedback Queue)</code></li>
</ul>
</li>
</ul>
<!-- notionvc: 7cc9be47-0680-4e1c-bf23-16979d13b9cc -->

---
진성