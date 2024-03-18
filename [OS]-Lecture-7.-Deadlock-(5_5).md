[유튜브 링크](https://youtu.be/8XbSgZ2JPQ8?si=IwzyLZ3GW3MwVEy0)

진구

RAG가 여기도 나오는군 ㅎㅎ (사실 여기가 형님)  

저 방법만 쓰면 데드락은 다 탐지되는걸까?  
리소스 양측에서 둘다 요구하고 있으면 어떤 프로새스 준다고 가정해도 상관없는 거겠지?  
한번 해보자  

프로새스 죽이는거랑 리소스 죽이는 거랑 왤케 차이가 커보이지?  

체크포인트 개념

뭔가 러프한 개념 설명이라 구체적 구현이 궁금하긴 하다.

  

   
---
세영

### Deadlock Detection

Deadlock 예방을 하지 않고, 발생했을 때 해결하는 방법

시원시원하네…

- RAG (Resource Allocation Graph: Directed, Bipartite graph) 사용
- 노드는 Resource와 Processor, 엣지는 둘 사이의 관계
- Unblocked Process: 필요한 자원을 모두 할당받을 수 있는 프로세스
- Graph Reduction
    - Unblocked process와 연결된 edge를 하나씩 지워가면서, 모든 edge가 지워지지 못하면 Deadlock 상태임
    - 단점:
        - 검사 주기가 짧아지거나 노드 수가 많아지면 overhead 증가

---

### Avoidance vs. Detection

- Avoidance:
    - 최악의 경우를 생각, Deadlock이 절대 발생하지 않음
- Detection:
    - 최선의 경우만 생각, Deadlock 발생하면 Recovery 시작

### Deadlock Recovery

- Process termination:
    - 데드락 관련 프로세스 일부를 종료
    - Cost model에 따라 종료 (cost는 다양하게 선택 가능)
        - Lowest-termination cost process first:
            - 종료시키는 비용이 가장 적은 프로세스부터 죽이는 방법
            - 불필요한 프로세스들이 종료될 수 있음
        - Minimum cost recovery:
            - 최소 비용으로 deadlock을 해소할 수 있는 프로세스를 선택
            - Complex, High overhead → O(2^k)
- Resource preemption
    - deadlock 상태 해결을 위해 선점할 자원을 선택해서 이 자원을 가지고 있는 프로세스를 종료시킴
    - Preemption cost model에 따라 종료
        - Minimum cost recovery method를 사용 → O(r)
- Checkpoint-restart method
    - 프로세스 수행 중 checkpoint마다 context를 저장
    - 프로세스 강제 종료 후 가장 최근의 checkpoint에서 재시작
    -