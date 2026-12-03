# 보완 보고서 — HSRP 장애 전환(Failover) 검증

> 팀 결과보고서([submitted-report_network-lab.pdf](submitted-report_network-lab.pdf)) 제출 이후, 제출본이 다루지 못한 부분을 직접 추가로 시험한 기록입니다.

## 1. 보완 배경

제출본은 HSRP를 `show standby brief`로 **상태만** 확인했습니다 (A1 Active 105 / A2 Standby 100 / VIP 공유). HSRP의 목적은 "Active 라우터가 멈춰도 통신이 이어지는 것"인데, 실제로 Active 장애 시 Standby가 역할을 넘겨받는지, 복구 후 원래대로 돌아오는지는 시험하지 않았습니다. 이 보고서는 그 부분을 채웁니다.

## 2. 시험 목적

| # | 확인할 것 |
|---|---|
| 1 | A1(Active) 장애 시 A2가 Active로 승격되는가 |
| 2 | 승격 동안 PC1의 통신이 얼마나 끊기고 다시 이어지는가 |
| 3 | A1 복구 후 `preempt` 설정에 따라 A1이 Active를 되찾는가 |

## 3. 시험 환경

- 도구: Cisco Packet Tracer 9.0
- 대상 파일: `topology/SKT-Aleph_BJH_P1-0820ing-1VPNe_Final.pkt`
- 시험 구간: 서버 구간 192.168.100.0/24 (게이트웨이 = VIP 192.168.100.254)

| 장비 | 인터페이스 | IP | HSRP |
|---|---|---|---|
| A1 (Router0) | Gi0/0 | 192.168.100.1 | group 1, priority 105, preempt |
| A2 (Router1) | Gi0/0 | 192.168.100.2 | group 1, priority 100(기본값), preempt |
| PC1 (A) | Fa0 | 192.168.100.10 | 게이트웨이 192.168.100.254 |

- 시험용 목적지: 라우터 C의 `3.3.3.2` (서버 구간 밖이라 게이트웨이를 반드시 거침)
- 통신 확인: PC1에서 `ping -t 3.3.3.2` 연속 실행

## 4. 시험 절차

| 단계 | 수행 |
|---|---|
| 0. 사전 확인 | A1에서 `show standby brief`, PC1에서 `ping -t 3.3.3.2` |
| 1. 장애 발생 | ping을 유지한 채 A1에서 `interface gi0/0` → `shutdown` |
| 2. 전환 확인 | A2에서 `show standby brief`, PC1 ping 로그 확인 |
| 3. 복구 | A1에서 `no shutdown` |
| 4. 복귀 확인 | A1·A2에서 `show standby brief`, PC1 ping 통계 확인 |

<div class="pb"></div>

## 5. 시험 결과

### 5.1 한눈에 보는 흐름

| 순서 | 상황 | A1 (priority 105) | A2 (priority 100) | PC1 → 3.3.3.2 ping |
|---|---|---|---|---|
| ① | 정상 | **Active** | Standby | 전부 응답 |
| ② | A1 `Gi0/0` 장애(`shutdown`) | Init (다운) | **Active로 승격** | timeout 2회 후 응답 재개 |
| ③ | A1 복구(`no shutdown`) | Speak → Standby → **Active** | Active → Standby | 복구 구간에서 일부 timeout |
| ④ | 복구 완료 | **Active** (Standby = A2) | **Standby** (Active = A1) | 정상 |

### 5.2 단계별 결과

| 단계 | 결과 | 판정 |
|---|---|---|
| 0. 사전 | A1 priority 105 **Active**, Standby 192.168.100.2, VIP 192.168.100.254. PC1 ping 전부 응답 | 정상 |
| 1. 장애 발생 | A1 로그 `Active -> Init`, `Gi0/0 administratively down`, EIGRP 이웃 192.168.100.2 down | 의도한 장애 |
| 2. 전환 | A2가 `Standby -> Active`로 승격. `show standby brief`: A2 priority 100 **Active**, Standby unknown | 전환 성공 |
| 2. 통신 | PC1 ping에서 `Request timed out` **2회** 후 응답 재개 | 약 2초 중단 후 복구 |
| 3~4. 복구 | A1 로그 `Speak -> Standby -> Active`. A1 priority 105 **Active** 복귀. 복구 직후 Standby는 `unknown`이었다가 잠시 뒤 `192.168.100.2`로 갱신 | `preempt` 동작 확인 |
| 4. A2 복귀 | A2 `show standby brief`: priority 100 **Standby**, Active 192.168.100.1 | 원래 역할로 복귀 |
| 전체 통계 | `Sent 275 / Received 267 / Lost 8 (3% loss)` | 아래 해석 참고 |

### 5.3 캡처 (빨간 박스와 번호가 확인할 부분입니다)

<div class="fig">

**그림 1. 시험 전 · 정상 통신 기준**

![그림 1](../images/failover/01-baseline-ping.png)

- ① 맨 처음 `Request timed out`은 ARP를 찾는 첫 패킷이라 생기는 정상 현상입니다.
- ② 이후 응답이 계속 오므로 PC1 → 3.3.3.2 경로가 정상입니다(8개 중 7개 응답).

</div>

<div class="fig">

**그림 2. 시험 전 · A1이 Active**

![그림 2](../images/failover/02-before-A1-active.png)

- ① A1 `show standby brief`: priority **105**, State **Active**, Standby는 192.168.100.2(A2), VIP 192.168.100.254.
- ② 이 상태에서 PC1의 `ping -t`가 전부 응답합니다. 이 ping을 끄지 않고 장애를 만듭니다.

</div>

<div class="fig">

**그림 3. 장애 발생 · A1을 내림**

![그림 3](../images/failover/03-failure-A1-shutdown.png)

- ① A1에서 `shutdown`하자 `Active -> Init`로 바뀌고 EIGRP 이웃(A2)이 끊깁니다.
- ② 그 순간 PC1 ping에 `Request timed out`이 **2번** 나온 뒤 곧바로 응답이 돌아옵니다.

</div>

<div class="fig">

**그림 4. 전환 결과 · A2가 Active로 승격**

![그림 4](../images/failover/04-failover-A2-active.png)

- ① A2 로그 `Standby -> Active`: A1이 사라진 것을 감지하고 역할을 넘겨받았습니다.
- ② `show standby brief`: A2 priority 100이 **Active**, Standby는 `unknown`(A1이 내려가 있으므로 정상). VIP는 그대로입니다.

</div>

<div class="fig">

**그림 5. 복구 · A1을 다시 올림**

![그림 5](../images/failover/05-recovery-A1-no-shutdown.png)

- ① `no shutdown` 후 A1 로그가 `Speak -> Standby -> Active`로 이어집니다. `preempt` 때문에 A1이 Active를 되찾습니다.
- ② 복구 구간에서는 PC1 ping에 `Request timed out`이 중간중간 섞입니다(Active가 다시 바뀌며 경로가 재수렴).

</div>

<div class="fig">

**그림 6. 복구 후 · A1 확인**

![그림 6](../images/failover/06-recovery-A1-active-standby-detected.png)

- ① 복구 직후 A1: **Active**, Standby `unknown`(A2의 hello가 아직 반영되기 전).
- ② 잠시 뒤 같은 명령: Standby가 `192.168.100.2`(A2)로 갱신됩니다.

</div>

<div class="fig">

**그림 7. 복구 후 · A2 확인**

![그림 7](../images/failover/07-recovery-A2-standby.png)

- ① 장애 중 A2: priority 100 **Active**, Standby `unknown`.
- ② 복구 후 A2: priority 100 **Standby**, Active는 192.168.100.1(A1). 원래 역할로 돌아왔습니다.

</div>

<div class="fig">

**그림 8. 전체 ping 통계**

![그림 8](../images/failover/08-ping-statistics.png)

- ① 시험 전체 동안 `Sent 275 / Received 267 / Lost 8 (3% loss)`.

</div>

## 6. 해석

- **장애 전환은 동작했습니다.** A1의 `Gi0/0`을 내리자 A2가 Active로 올라와 VIP 192.168.100.254를 이어받았고, PC1은 게이트웨이 설정을 바꾸지 않고도 통신이 이어졌습니다. 이로써 제출본에서 상태만 확인했던 이중화가 실제 장애 상황에서도 동작함을 확인했습니다.
- **복구도 설계대로였습니다.** A1과 A2 모두 `preempt`를 켰고 A1의 priority가 더 높아, A1이 복구되자 Active를 되찾고 A2는 Standby로 돌아갔습니다.
- **손실은 총 8개(3%)였습니다.** 장애 발생 구간에서 2개가 확인됐고, 나머지는 복구 구간(A1이 Active를 되찾고 라우팅이 다시 수렴하는 동안)에서 발생한 것으로 보입니다. 복구 구간 캡처에서 직접 확인되는 timeout은 일부(3개)뿐이므로, 구간별 정확한 개수는 이 시험으로 단정하지 않습니다.
- 장애 때(약 2패킷)보다 **복구 때 손실이 더 많았습니다.** `preempt`로 Active가 다시 바뀌는 과정에서 경로 재수렴이 추가로 일어나기 때문으로 해석합니다.

## 7. 한계와 후속 과제

- Packet Tracer는 시뮬레이션이라 실제 장비와 전환 시간이 다를 수 있습니다. HSRP 기본 hold time은 10초이지만 이 시험에서는 약 2초만 중단됐습니다.
- 시험한 것은 A1의 `Gi0/0` 인터페이스 장애 한 가지입니다. A1의 업링크(Serial)가 끊기는 경우는 HSRP 인터페이스 트래킹이 없어 전환을 일으키지 않으므로, `standby 1 track`을 설정해 시험하는 것이 후속 과제입니다.
- 복구 구간의 손실을 줄이려면 `standby 1 preempt delay minimum` 설정을 검토할 수 있습니다.
- 한 번의 시험 결과이므로 반복 시험으로 평균을 내지는 않았습니다.
