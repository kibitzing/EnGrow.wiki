[유튜브 링크](https://youtu.be/qmtOsmixfsA?si=7s0EHpfBOwbNyn_j)

진구

---
세영

## Deadlock Avoidance

시스템의 상태를 감시해서 deadlock 걸릴 것 같은 자원은 할당 요청을 보류하는 것

→  시스템을 Safe state (모든 프로세스가 정상적으로 종료 가능한 상태)를 만드는 것

### Avoidance의 방법

- 프로세스의 수 고정
- 자원의 종류와 수 고정
- 프로세스가 요구하는 자원 및 최대 수량 알고 있음
- 자원은 사용 후 반드시 반납

→ 현실적으로 불가능한 조건들이기 때문에 이론만 보자~

---

### Banker’s Algorithm (Dijkstra)

- Avoidance의 간단한 이론적 기법
- 한 종류의 자원이 여러 개 존재한다고 가정
    - 은행에 10만원이 있고, 고객 P1, P2, P3가 있음
    - 고객은 다음 날 돈을 무조건 갚음
    - 고객들에게 어떤 순서대로 돈을 배분해야 하는지 계산하고, 순서를 찾지 못하면 자원 할당을 거절하는 알고리즘
    - 순서(Safe sequence)가 하나 이상 존재하면 Safe state

---

### Habermann’s Algorithm

- 여러 종류의 자원이 여러 개 존재
- Banker’s algorithm의 확장판

---

- 단점:
    - 항상 시스템을 감시해야 해서 overhead 발생
    - 자원 활용 효율이 낮아짐 (할당받을 수 있어도 safe state 유지를 위해 할당을 안해주기 때문)
    - 현실적으로 불가능한 방법들