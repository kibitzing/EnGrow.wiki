[유튜브 링크](https://youtu.be/ctfTntZ-RBo?si=4eaUt_Qy7h43yqCx)

---
진구

- 하이브리드 = 페이징+세그멘트 
- 사실은 세그먼트 먼저 하고 페이징 한다
- 근데 세그먼트의 단점이 오버헤드 아니었나? 메모리 (테이블) 관점에서는 오히려 늘어난 느낌..
- 아마 메모리가 차지하는 공간 관점 보다는 할당해주는 오버헤드 였던듯

---
세영

### Hybrid Paging/Segmentation

- 논리 단위의 segment로 분할 → segment를 고정 크기의 page로 분할
- Address Mapping: v = (s, p, d)
    - segment_number, page_number, offset_in_page
- SMT, PMT 모두 사용 (프로세스마다 SMT, Segment마다 PMT)
    - SMT에는 residence bit가 빠지고 PMT address가 추가
    - PMT가 residence bit를 가짐
- 한계점:
    - 전체 테이블 수 증가: 메모리 소모가 크고 address mapping이 복잡
    - Direct mapping은 메모리 접근이 3배