[유튜브 링크](https://youtu.be/mTFYeZwPj0s?si=1i71w9jH_g1f9NJH)

---
진구

- page: 책의 페이지가 페이지마다 크기가 다르지 않은 것을 생각하면 쉽다. 같은 크기로 프로세스 메모리를 잘라서 관리한다.
- 페이지를 알아도 어디서 부터 시작할지가 중요. 책의 시작을 찍어주는게 b (base address)
- real memory address = b + p * p_size + d
- paging은 크기 위주로 잘라서 공유나 보안에는 약하다고 함
- 다이렉트는 그냥 하면 되고, associate mapping은 하드웨어의 도움을 받음. 페이지 체크를 병렬처리해주는 하드웨어 (TLB), 비싸다고 함
- 하이브리드는 그냥 최근에 본 친구들을 TLB에 얹어두는 것
- page 가 메모리에 없고 스왑 메모리에 있으면 page fault가 난다고 함. 이게 성능에 안 좋다고.. 자주 보던 segmentation fault 가 생각나네.


---
세영