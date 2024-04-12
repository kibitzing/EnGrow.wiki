[유튜브 링크](https://youtu.be/ByQmerWj1bg?si=fDDFB48ILHwTIJx0)

---
진구
- 긴 강의라 이틀에 나눠서 진행
- 지금까지는 메모리를 고정해두고 윈도우는 가변이었다면 이제는 메모리가 가변인 기법들을 배움
- working set algorithm
  - window size 를 정해두고 그 시간 안에 있는 페이지들만 기억해둠
  - 페이지 폴트만으로 성능 계산하면 안 된다고 함 (왜지?)
  - 평균 로드된 페이지도 같이 계산해야하는 듯
  - working set을 계속 보고 있어야하므로 오버헤드가 있음

- working set을 계속 보고 있어야할까? window size 를 정해둬야만 할까?
  - 아니다; 이것 또한 베리어블로 둘 수 있다.
  - 스레시홀드를 정해두고, 페이지폴트 생길 때마다 얼마만에 생겼는지 관찰한다.
    - 만약 정해둔거보다 더 빨리 발생했다면 --> 윈도우 사이즈 키우기
    - 만약 정해둔거보다 더 늦게 발생했다면 --> 유지 또는 사이즈 줄이기 (정한 윈도우 사이즈 안에 보고 있지 않은 페이지 지우기)

- vmin 알고리즘
  - 이것도 아이디얼 알고리즘
  - 미래를 알아야 함
  - 미래에 이 페이지를 볼 것이라면 유지, 아니면 유지하지 않기
  - 미래를 보는 델타값을 정해두는데 이게 옵티멀델타인가?
    - 이건 페이지 유지비용과 페이지폴트 비용을 고려하여 결정
---
세영

Replacement Strategies - Variable allocation

---

Working Set algorithm

- Working Set: Process가 특정 시점(∆)에 자주 참조하는 page들의 집합
- W(t, ∆) = [t-∆, t]동안 참조된 page들의 집합
- Locality 기반, Memory allocation이 가변이고 ∆이 고정됨 → ∆의 값이 성능을 결정
- 프로세스가 변하면 Working set이 변하므로 working set 크기가 변해야 함
- 성능 평가할 때는 page fault 뿐만 아니라 page frame 할당받은 개수도 있어야 함

---

Page Fault Frequency (PFF) algorithm

- Page fault가 나면 관리하자 → low overhead
- Residence set size를 page fault rate에 따라 결정
- Process:
    1. page fault 발생 시 IFT (Inter Fault Time) 계산
    2. IFT > t → 페이지 폴트 적으니까 IFT 동안 참조된 page들만 유지
    3. IFT ≤ t → 페이지 폴트 자주 일어나니까 page 유지하고 현재 참조된 Page를 추가 적재 (메모리 할당 증가)

---

Variable MIN (VMIN) algorithm

- 평균 메모리 할당량과 page fault 발생 횟수 모두 고려했을 때의 Optimal
- Page reference string을 미리 알고 있어야 해서 구현 불가능
    - page r이 t에 참조되면, r이 (t, t + ∆] 사이에 다시 참조되는지 확인
- 최적 성능을 위한 ∆ 값은? `∆ = R / U`
    - U: page를 한 번의 참조 시간동안 유지하는 비용
    - R: page fault 발생 시 처리 비용