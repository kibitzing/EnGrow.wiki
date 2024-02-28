[유튜브링크](https://youtu.be/Zps0ckSvKys?si=0JWAgJ6JSU4q8RPz)

---
진구

하드웨어로 쉽게 되면 진작 좀 해주지..!  
근데 한 인스트럭션으로 진짜 되는 걸까?
한 인스트럭션의 정의나 구성은 어떻게 되는 걸까 이런게 궁금해진다.

while문은 계속 있어서 비지 웨이팅은 여전히 존재.

OS의 역사 자체가 문제 발견과 해결의 연속이다.
이런거만 잘 봐둬도 문제해결 능력이 덩달아 같이 좋아질 것 같다.


---
세영

[Lecture 6 - Process Synchronization and Mutual Exclusion (3/7)](https://www.notion.so/yy0867/Process-Synchronization-and-Mutual-Exclusion-3-7-45716ade363246148ea515518d573d26)

# Mutex H/W Solutions

- H/W → TAS(Test-And-Set) instruction
    - 하나의 명령어로 LOAD → OPERATION → STORE 을 한 번에 수행할 수 있는 명령어
    
    ```cpp
    bool TAS(bool *target) {
    	// 함수 내의 코드는 하나의 명령어로 수행됨
    	bool temp = *target;
    	*target = true;
    	return temp;
    }
    
    bool lock = false; // Global variable
    
    // == In process ==
    while (TAS(&lock));
    
    // Critical Section
    
    lock = false;
    ```
    
    - 프로세스가 3개 이상이면 Bounded waiting 조건 위배
        - i번이 TAS 진입하기 직전에 j, k, l, m, …이 계속 TAS를 먼저 진입하면 i는 계속 대기
    - N-Process는 waiting이라는 배열을 통해 해결 가능
- 구현이 간단해졌지만 여전히 `while`이 있으므로 Busy Waiting이 발생