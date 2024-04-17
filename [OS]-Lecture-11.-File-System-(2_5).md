[유튜브 링크](https://youtu.be/bRwjKvmeyZQ?si=Ekdi730WBPB_-sWz)

---
진구

- 파일시스템 용어 정리 (쉽다)
- 파일이란? 보조기억장치에 저장되는 연관된 데이터의 집합
- 디렉토리: 폴더
- 파티션: 물리말고 논리 디스크
- 접근 방법 세가지: 순차, 다이렉트, 인덱싱
- 시스템콜로 파일, 폴더 만들고 지우고 수정하고 옮기고 등등 제공해야함

---
세영

File System

- File: 보조기억장치에 저장된 연관된 정보의 집합
    - 보조기억장치 할당의 최소 단위, Byte들의 집합
    - Program file, Data file로 분류
    - Text file, Binary file로 분류
    - 다양한 속성을 가지고 있음
    - Operations: CRUD, Reposition(mv) 등 → OS는 system call로 operation들을 제공해야 함
    - Access: Sequential (`fgetc()`), Directed (`seek()`), Indexed (`file[index[2]]`)
- Directory structure: 파일들의 정보를 구성 및 제공
    - Operations: List, CRUD, Rename, Traverse → OS는 system call로 operation들을 제공해야 함
- Partition: Directory의 집합을 논리/물리적으로 구분 (Virtual disk)
- Mounting: 현재 file system을 다른 file system에 붙이는 것