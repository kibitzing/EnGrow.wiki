[유튜브 링크](https://youtu.be/HGT8HbbB_3w?si=xnVxWiFjNBCEqaiL)

---
진구

- 디스크 얼로케이션 어떻게 할건지?
  - continuous: 접근성 훌륭, 유연성 떨어짐
  - linked allocation: 링크드리스트 처럼, 유연하지만 직접접근 비효율적
  - indexed allocation: 책의 목차나 인덱스처럼 테이블로 주소 잘 적어둠, 직접접근 효율적, 순차적으로는 비효율이라고 함
- free space 어떻게 관리할지?
  - bitmap: 빈 블록 안 빈 블록 일일히 관리
  - -> 이걸 그룹으로 묶으면 counting: 쭉 빈 부분을 테이블로 관리
  - linked list: 그냥 비효율적..ㅋ
  - -> 이걸 그룹으로 묶어서 링크 걸면 grouping

---
세영
