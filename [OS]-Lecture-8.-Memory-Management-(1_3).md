[유튜브 링크](https://youtu.be/es3WGii_7mc?si=3LMTNWPqJHlg34ku)

진구

벌써 프로세스 끝, 메모리 시작.

역시 작더라도 꾸준함이 중요하다.

메모리 개념 설명, 컴파일 과정과 실행 과정 중 메모리 로드 시점 설명.  
느리지만 않으면 늦을 수록 (lazy) 할 수록 좋은듯 하다. (효율적)
 
---
세영

- 메모리 구조
    - 레지스터, 캐시, 메인 메모리, 보조기억장치
    - OS(SW)가 관리하는 것은 주기억장치, 보조기억장치
- Block
    - 보조기억장치와 주기억장치의 데이터 전송 단위, 1~4 KB
- Word
    - 주기억장치와 레지스터 사이의 데이터 전송 단위, 16 ~ 64 bits
    - 모두 그렇진 않지만 레지스터의 크기가 32/64 bit 시스템을 결정하고, Word도 이에 맞춰짐
- Address Binding
    - 프로그램 논리 주소를 메모리의 물리 주소로 매핑하는 작엄
    - Compile time / Load time / Run time 시점으로 나눌 수 있음
        - Compile time binding
            - 코드가 Object module로 컴파일 될 때 바인딩
            - 컴파일러가 코드를 완벽하게 이해해야 함
            - 프로그램 전체가 메모리에 올라가야 함
        - Load time binding
            - Object module들이 Linker를 통해 Load module로, Load module과 System library가 Loader를 통해 바이너리로 변환되는 과정에서 바인딩
            - 컴파일할 때 상대 주소(0번 + n번으로 가정, 실제 메모리 시작 위치가 400이면 400 + n번에 할당)를 생성하고 Load time 때 주소를 재설정
        - Run time binding
            - 바이너리가 실행 중에 바인딩
            - 프로세스가 Running 상태가 될 때마다 메모리 위치가 이동할 수 있음
            - MMU(Memory Management Unit)의 도움이 필요, 대부분의 OS가 사용하는 방식
- Dynamic Loading
    - 모든 루틴(함수 등)을 교체 가능한 형태로 디스크에 저장, 호출 시점에 메모리에 올림
    - 효율적으로 메모리 사용 가능
- Swapping
    - Swap memory 왔다갔다