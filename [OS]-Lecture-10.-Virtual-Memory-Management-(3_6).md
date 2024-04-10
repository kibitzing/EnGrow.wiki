[유튜브 링크](https://youtu.be/xLovOdiRtjI?si=BS1PnWt1OZ041YFe)

---
진구
- upper bound lower bound를 정해두고 고안한 알고리즘을 평가하는 사고방식 Min 알고리즘이 ub, random이 lb
- FIFO: 가장 쉽다. 가장 먼저 들어온 녀석을 내보낸다. 근데 성능이 별로 좋지 않다.
  - 메모리를 더 줘도 페이지폴트는 더 일어난다....??! (FIFO Anomaly라고 한다)
  - 로컬리티를 고려하지 않음 (자주 사용하는 걸 고려해줘야한다)

- LRU: 사용한지 가장 오래된 녀석을 내보내자.
  - 가장 먼저 온 것이 아님.
  - 최근에 사용했을 수록 또 사용될 가능성이 있다. (locality)
  - 성능이 가장 좋은편 
  - 단점도 있다. 참조시 마다 시간을 기록해야 함 (언제 참조했는지)
  - 루프 다 돌기 위해 필요한 메모리를 받지 못하면 페이지폴트 폭증.. (메모리 할당 높여줘...) 

- locality가 중요하다.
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