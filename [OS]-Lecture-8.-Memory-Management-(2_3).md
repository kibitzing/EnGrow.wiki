[유튜브 링크](https://youtu.be/te-GU7NKa5Y?si=c990HpK6At-i7Zz4)

진구

오호 꽤 쉽다. 프로세스 하다 와서 그런가..  

fixed partition 매우 간단  

프로그래밍에서 처음에는 대충 한 거 같지만 이런 간단한 어프로치가 좋긴 한듯.    
엣지케이스가 많을 거 같지만 많은 경우 꽤 효과적일 것 같다.
엣지케이스=fragmentation  
저렇게 낭비되는거 못 참는 사람들 있을 것 같다.    


---
세영

## Continuous Memory Allocation

프로세스를 연속된 메모리 공간에 할당하는 정책

- 정책:
    - Multiprogramming degree: 메모리에 동시에 올라갈 수 있는 프로세스 수
    - 메모리 공간 크기, 분할 방법 등

### Uni-programming

`Multiprogramming degree = 1` 

- 프로그램의 크기 > 메모리 크기인 경우
    - Overlay structure로 해결할 수 있는데, 프로그램을 사용자가 여러 부분으로 나눠서 현재 필요한 부분만 메모리에 올리는 방법 → 사용자가 프로그램 흐름 및 자료 구조를 모두 알고 있어야 함
- 커널 및 다른 프로세스 메모리 침범 가능성
    - 커널 및 다른 프로세스의 의 메모리 경계에 Boundary register를 두어서 침범하지 못하게 함
- 자원 낭비
    - Multi-programming으로 해결

### Multi-programming

`Multiprogramming degree > 1`

- Fixed partition
    - 메모리 공간이 고정된 크기로 미리 분리되어 있음
    - Partition count == Multiprogramming degree
    - 문제점:
        - Fragmentation
            - Internal Fragmentation: 파티션 > 프로세스 → 메모리 낭비 발생
            - External Fragmentation: 남은 파티션 < 프로세스 → 남아 있는 메모리 용량은 있지만 연속되어 있지 않아서 들어가지 못함
- Variable partition
    - 다음 시간..