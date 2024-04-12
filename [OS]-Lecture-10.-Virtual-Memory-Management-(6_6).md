[유튜브 링크](https://youtu.be/_QpNwu_MYck?si=wfezb1oB8WcuJnL2)

---
진구
- 드디어 가상메모리도 끝..!
- 가상 메모리 왜 중요하더라..?
  - os 가 다 해주긴 하지만 내 프로그램에서 메모리 관리 효율적으로 하려면 어떻게 동작하는지 알긴 해야함
- 페이지 사이즈 요즘은 커지는 추세
  - cpu빨라지는 속도를 디스크가 못따라간다  

---
세영

<p>Other considerations</p>
<ul>
<li>
<p>page size:</p>
<ul>
<li>적당해야 함. 시스템 특성에 따라 다름</li>
<li>일반적인 page size: 128 bytes ~ 4mb</li>
</ul>

  | Small page size | Large page size
-- | -- | --
Kernel overhead | page table이 커지므로 증가 | page table이 작아지므로 감소
내부 단편화 | 감소 | 증가
I/O 시간 | 증가 | 감소
Locality | 향상 | 저하
Page fault | 증가 | 감소


</li>
<li>
<p>Program restructuring</p>
<ul>
<li>가상 메모리 시스템 특성에 따라 프로그램을 다르게 구현해서 성능을 높일 수 있음</li>
</ul>
</li>
<li>
<p>TLB Reach</p>
<ul>
<li>TLB를 통해 접근할 수 있는 메모리의 양 = Number of entries * page size</li>
<li>Hit ratio를 높이려면
<ul>
<li>TLB의 크기 늘리기 (비쌈)</li>
<li>Page 크기 증가 or 다양한 page size 지원 → OS 지원 필요한데 요즘 OS가 똑똑해짐</li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: 5bcc513c-d941-47a6-ad9e-a9c8ae612f9f -->