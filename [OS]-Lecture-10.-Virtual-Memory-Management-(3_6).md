[유튜브 링크](https://youtu.be/xLovOdiRtjI?si=BS1PnWt1OZ041YFe)

---
진구
- upper bound lower bound를 정해두고 고안한 알고리즘을 평가하는 사고방식 Min 알고리즘이 ub, random이 lb
---
세영

<p>Replacement strategies</p>
<ul>
<li>할당받은 페이지가 꽉 찼을 때 어떤 페이지를 교체할 것인지에 대한 전략</li>
<li>Locality를 활용</li>
</ul>
<p>Fixed allocation: 각 프로세스에게 정해진 수만큼의 페이지를 할당</p>
<ul>
<li>Min algorithm: page fault freq. 를 최소화하는 방법, 가장 오랫동안 참조되지 않을 페이지를 교체, 하지만 알 수가 없음</li>
</ul>

알고리즘 | 방법 | 장점 | 단점
-- | -- | -- | --
Min | Page fault frequency를 최소화. 가장 오랫동안 참조되지 않을 페이지를 교체 | 최적의 기법 | 가장 오랫동안 참조되지 않을 페이지를 알 수 없음 → 구현 불가능 (성능 비교 대상으로 사용)
Random | 무작위로 교체 | 부하가 적고 간단함 | 좋은 방법은 아님, 비교 대상으로 사용 (이것보단 좋아야 한다)
FIFO | 가장 오래된 page를 교체 | 간단한 방법 | page 적재 시간을 기록해야 함, 자주 사용되는 페이지가 교체될 가능성이 높음, locality에 대한 고려가 없음
LRU (Least recently used) | 가장 오랫동안 참조되지 않은 page를 교체 | Locality를 잘 활용, Min 알고리즘과 가장 비슷한 성능 | page 참조 시마다 시간을 기록해야 함 (간소화된 시간 기록으로 어느정도 해결), Loop에 필요한 page frame 크기보다 작은 수의 frame이 할당된 경우 page fault가 급격히 증가
  |   |   |  
  |   |   |  


<!-- notionvc: 3e28ba14-0b4d-4d57-b0d8-217da0a9cb64 -->