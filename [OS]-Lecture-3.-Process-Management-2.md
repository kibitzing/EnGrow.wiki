[유튜브 링크](https://youtu.be/MJTr37lgaMA?si=0yvhlOVGtDI1uJDh)
---
진구

인터럽트 (unexpected, external)
- oo check interrupt: oo 에 문제가 있으면 알려 줌

쿡 찌른다

인터럽트 발생 -> 일단 중단 (커널 개입, 그냥 중단하면 안되니까 context saving) 
- 파악하고
  - 처리할지
  - 무시할지 
- interrupt handler & Interrupt service (얘는 하나의 프로그램) 개념

OS는 CPU가 간간히 돌리나? 그게 궁금해지네.

> SY: 저도 궁금해서 찾아봤는데 커널은 부팅부터 종료까지 메모리에 올라가있긴 하지만, 프로세스처럼 계속 실행되지는 않고 시스템 타이머/다른 인터럽트나, 시스템 콜이 들어오면 실행된다고 합니다. 그러면 CPU가 커널 모드로 전환되어서 커널 작업을 처리하고 완료되면 사용자 모드로 돌아간다고 합니다. + 스케줄링 알고리즘은 타이머 인터럽트같이 주기적으로 이루어진다고 하네용
---
세영

퇴근하면서 망각해버렸네요 ㅋㅋ;

[Lecture 3 - Process Management (2/2)](https://yy0867.notion.site/Process-Management-2-2-1cabefda22d742eeb96c3f325426e7e4?pvs=4)

## 인터럽트 (Interrupt)

- 예상치 못한, 외부에서 발생한 이벤트
- I/O, Clock, Console, Program/Machine check, System Call, …

### 처리 과정

- 인터럽트 발생 → 커널의 개입으로 프로세스 중단 (이 때 Context Saving) → [인터럽트 처리]
- [인터럽트 처리]
    - 발생 장소, 원인 파악 → 처리해야 하는지 결정 (인터럽트 벡터) → 인터럽트 서비스 루틴 실행 (이것도 하나의 프로세스)
- 처리 완료 후에는 해당 프로세스가 다시 올라가는 것이 아니라 Ready 상태에 있던 최우선순위 프로세스가 들어감

## Context Switching

- Context: CPU Register, Code, Data, Stack, PCB 등
- 커널이 관리
- Switching = Saving + Restoring
- OS의 성능에 큰 영향을 미치므로 줄이는 것이 중요 (스레드 사용 등)