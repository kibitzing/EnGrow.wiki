https://youtu.be/CtOggyroUeA?si=WrI34l-gCI7uRi2e

---
진구

---
세영

I/O Mechanisms

- Processor controlled memory access
    - Polling: 프로세서가 주기적으로 I/O 장치의 상태 확인
        - 장점: 간단, I/O 장치가 빠르고 데이터 전송이 잦은 경우 효율적
        - 단점: 계속 polling해야 하므로 프로세서의 부담이 큼, 특히 I/O 장치가 느린 경우 치명적
    - Interrupt: I/O 장치가 작업이 완료되면 자신의 상태를 프로세서에게 전달
        - 장점: polling 대비 부하가 적음, 불규칙적 요청 처리에 적합
        - 단점: Interrupt handling 부하
    - 단점: 프로세서가 모든 데이터 전송을 처리
- Direct Memory Access (DMA)
    - I/O ↔ Memory 데이터 전송을 프로세서 개입 없이 수행
    - 프로세서는 데이터 전송의 시작 / 종료만 관여

I/O Service of OS

- 커널 입출력 서브시스템이 I/O 서비스를 제공
    - I/O 스케줄링 (처리 순서 경정, 공평한 처리 등), 에러 핸들링, 기기 정보 관리 등
    - Buffering: I/O 장치와 프로그램 사이의 데이터를 버퍼에 임시 저장 → 전송 속도 차이 문제를 해결
        - ex) 프로세서는 1초에 100개를 주는데 디스크는 1초에 10개만 처리할 수 있으면 90개가 날라갈 수 있음 → 속도를 맞추기 위해 정보를 버퍼에 임시 저장
    - Caching: 자주 사용되는 데이터를 미리 복사, hit 시 I/O 생략
    - Spooling: 한 I/O 장치에 여러 프로그램이 요청을 보냈을 때 출력이 섞이지 않도록 하는 기법 → 디스크 공간에 각 프로그램의 요청을 모아두었다가, 하나씩 I/O 장치에 전송