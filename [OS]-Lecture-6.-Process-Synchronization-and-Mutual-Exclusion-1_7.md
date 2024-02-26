[유튜브링크](https://www.youtube.com/watch?v=wdaf2gy83uU&list=PLBrGAFAIyf5rby7QylRc6JxU5lzQ9c4tN&index=12)
---
진구

오 중요한고..

- shared data: 공유되는 자원 (데이터)
- critical session: 그걸 건드리는 코드
- mutual exclusion: 동시에 건드리는 걸 막는 동작

로드-> 실행-> 저장  
이걸 수행하는 두 프로세스가 있다고 했을 때,  
로드, 로드 -> 실행,실행 -> 저장,저장  
하면 문제가 생긴다.  
[로드실행저장] <- 이렇게 딱 막아줘야 함.  

mutual exclusion 동작은 세가지 조건을 충족시켜야 함
- mutual exclusion: 하나가 들어가 있으면 다른 애들은 기다려
- progress: 아무도 안 들어가 있으면 들어가야지 안들어가고 뭐함
- bounded waiting: 무한정 기다리면 안 됨 

이거 어떻게 구현해야 할까? 재밌는 퀴즈다.
턴 어프로치, 플래그 어프로치


---
세영

[Lecture 6 - Process Synchronization and Mutual Exclusion (1/7)](https://yy0867.notion.site/8fed6c0c2b854c85b2ddd3d1ea7f7db7?pvs=4)

# 동기화

- 공유 자원을 여러 프로세스가 함께 접근하면 문제가 발생할 수 있음
    - “병행적으로 수행중인 비동기적 프로세스들이 공유 자원에 접근할 때 문제가 발생할 수 있음”
- 그래서 서로 동시에 사용하지 못하도록 정보를 공유하며 맞추는 작업

---

### 용어

- 공유 데이터
    - 여러 프로세스들이 공유하는 데이터
- 임계 영역
    - 공유 데이터를 접근하는 코드 영역
- 상호배제 (Mutual Exclusion)
    - 둘 이상의 프로세스가 동시에 임계 영역에 진입하는 것을 막는 것

---

```cpp
// Before execution
int shared_data = 0

// Process A
shared_data = shared_data + 1

// Process B
shared_data = shared_data + 1

// Process A (Register)
LOAD R1, shared_data
ADD shared_data, 1
STORE R1, shared_data

// Process B (Register)
LOAD R1, shared_data // 이 때 Process A에서 LOAD는 했지만 ADD하기 전이라면 얘도 0을 가져옴
ADD shared_data, 1 // 그래서 ADD 1하면 shared_data는 1, 이 때 Process B는 STORE R1, shared_data를 실행해서 1이 저장됨
STORE R1, shared_data // Process B 입장에선 shared_data가 1이기 때문에 STORE R1, shared_data를 실행해서 다시 1이 저장됨

// 결과는 1
```

---

## Mutual Exclusion

- Primitives (기본 연산)
    - `enterCS()` → Critical Section 진입 전 검사
        - 화장실 들어가기 전에 노크하는 거
    - `exitCS()` → Critical Section 진입 후 처리
        - 화장실 쓰던 사람이 나올 때 비었다고 알려주는 거
- 완성 조건은 다음과 같음
    - 상호 배제 (임계 영역에 프로세스가 있으면 다른 프로세스의 진입을 금지)
    - 진행 (임계 영역과 관련 없는 프로세스는 임계 영역의 진입을 방해하면 안됨)
    - 한정 대기 (프로세스의 임계 영역 진입은 유한 시간 내에 허용되어야 함)

---
진성
