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

---
진성
