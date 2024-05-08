https://youtu.be/xlKz4HteK0U?si=-VV-EN_4tAjPznim
---
진구
- 디스크 까지 최적화 해야하나? 라는 생각이 족므 들긴 했음.. ㅋㅋ 
- 그래도 최적화해두면 꽤 성능 높인다고 함. 얼마나 좋아지려나?
- 그래도 완강에 가까워지닌 사용하는 알고리즘들이 비슷비슷 하다는게 느껴진다.
  - 처음에는 거의 부르트 포스로 아니면 FIFO처럼 거의 로직 없는 형태
  - 그 다음에는 뭐 하나에 최적화 함, 여기서는 가장 가까운 곳
  - 그러면 이 때 보통 문제가 생김, 여기서는 starvation
  - 그 문제를 해결하는 다음 알고리즘 (스캔)
  - 그리고 장점들을 잘 합친 끝판왕 등장

---
세영

<p>Disk access 처리 순서 결정 → Disk system 성능 향상</p>
<p>평가 기준으로 Throughput, Mean response time, Predictability</p>
<p>Data access time: Seek time → Rotational delay → Data transmission time</p>
<ul>
<li>
<p>Seek time 최적화:</p>

알고리즘 | 방법 | 장점 | 단점 | 적합한 시스템
-- | -- | -- | -- | --
FCFS | 요청 도착 순서에 따라 처리 | 간단, 공평한 처리 가능 | 최적 성능 달성에 대한 고려가 없음 | 디스크 접근 부하가 적은 시스템
SSTF | 현재 head에서 가장 가까운 요청 먼저 처리 | Throughput 증가, 응답시간 감소 | Predictability 감소, Starvation 발생 가능 | 일괄처리 시스템
Scan | 현재 head 진행 방향에서 가장 가까운 요청 먼저 처리, 끝에 도착하면 방향 바뀜 | SSTF의 starvation 문제 해결, Throughput 및 평균 응답시간 우수 | 진행 방향 반대쪽 끝의 요청 응답시간 증가 |  
C-Scan | Scan + Head가 미리 정해진 방향으로만 이동 (마지막 cylinder 도착 후 시작 cylinder로 이동 후 재시작) | Scan 대비 균등한 기회 제공 | 시작 cylinder로 이동하는 시간 낭비 |  
Look | Scan, C-Scan에서 진행 방향 요청이 없으면 방향 전환 | Scan의 불필요한 head 이동 제거 |   |  


</li>
</ul>

<ul>
<li>
<p>Rotational Delay 최적화:</p>

알고리즘 | 방법 | 장점 | 단점 | 적합한 시스템
-- | -- | -- | -- | --
SLTF (Shortest Latency Time First) | Sector queuing 알고리즘 사용, 섹터마다 큐가 존재하고 헤드가 섹터에 도착하면 해당 큐의 요청을 처리 | 간단 |   |  
SPTF (Shortest Positioning Time First) | Positioning Time (= Seek time + rotational delay)이 가장 작은 요청 먼저 처리 | Throughput 증가, 평균 응답 시간 감소 | 가장 안쪽과 바깥쪽 cylinder의 starvation 발생 가능 → Eschenbach scheduling으로 해결 |  


</li>
</ul>