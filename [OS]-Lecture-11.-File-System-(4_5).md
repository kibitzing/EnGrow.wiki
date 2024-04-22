[유튜브 링크](https://youtu.be/zrzbETkxljM?si=zI3AmYve6tEeTH8g)

---
진구
- 권한 관리
  - 글로벌 매트릭스는 너무 큼 (빈 공간도 많고)
- 행과 열로 나눠서 빈건 버리자
- 행만: 유저가 어디 권한을 갖고 있는지 = capability list
- 열만: 파일이 누구에게 권한을 주고 있는지 = accessibility 
- 추천시스템도 행렬 큰데.. ㅎㅎ


---
세영

File protection: 파일에 대한 부적절한 접근 방지

### Mechanism

- Password 기법: 각 파일들에 비밀번호 부여 (비현실적)
- Access Matrix 기법:
    - 범위(domain, 사용자)와 개체(object, 파일) 사이의 접근 권한 명시
    - Access right: `<object-name, rights-set>`

### Access Matrix Implementation

- Global table:
    - 시스템 전체 파일들에 대한 권한을 한 테이블로 유지
    - 테이블이 너무 커짐
- Access List:
    - 파일마다 도메인에 대한 권한을 저장
    - `Access(File) = {<Domain1, Rights1>, <D2, R2>, ...}`
    - 실제 OS에서 많이 사용됨
        - Unix: rwx(owner) | rwx(group) | rwx(universe)
    - Object 별 권한 관리가 용이하지만, 매 접근마다 권한을 검사해야 해서 느림
- Capability List:
    - 도메인마다 파일에 대한 권한을 저장
    - `Capability(File) = {<File1, Rights1>, <F2, R2>, ...}`
    - 신분증같은 역할, 매번 리스트를 보는 부담이 줄어듬
    - 하지만 보안을 위해 OS(Kernel)가 capability list 자체를 보호해야 하므로 오버헤드 발생 가능
    - Object별 권한 관리가 어려움
- Lock-key:
    - Object는 lock, Domain은 key를 가짐
    - 시스템이 key list를 관리해야 하는 부담

---

- 많은 OS들이 Access / Capability 개념을 함께 사용
    - 한 번 접근 시 출입증을 발급받으면 그 동안 계속 쓰고, 볼일 다 보면 출입증 반납