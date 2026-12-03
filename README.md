# Network Security Lab — 본사·지사 라우팅 / HSRP / GRE / ACL 구축

Cisco Packet Tracer(9.0)로 SKT 본사·지사·외부 사용자 구간을 잇는 가상 네트워크를 구성하고, 라우팅·게이트웨이 이중화·터널·접근 제어가 의도대로 동작하는지 검증한 실습 프로젝트입니다. 장비 연결과 설정은 각자 개인 Packet Tracer 파일로 진행했고, 결과는 3인이 하나의 보고서로 정리해 제출했습니다. 이 저장소의 `.pkt`는 직접 구성한 파일입니다.

> 이 문서의 구성 내용은 저장된 `.pkt` 파일을 직접 열어 장비별 running-config와 케이블 연결 정보를 추출해 정리한 것입니다. 검증 결과(ping·WEB·FTP)는 팀 결과보고서의 캡처를 근거로 하며, 파일에서 재현한 값이 아닙니다.

## 문서

| 문서 | 내용 |
|---|---|
| [팀 결과보고서 (제출본, PDF)](docs/submitted-report_network-lab.pdf) | 과제로 제출한 보고서. 역할별 구성·검증 결과 |
| [portfolio-prep/PORTFOLIO_BRIEF.md](portfolio-prep/PORTFOLIO_BRIEF.md) | 포트폴리오 사이트를 만들 때 참고하는 정리 문서 (소개 문안, 이미지 경로, 사실관계 주의점) |
| [보완 보고서 (HSRP 장애 전환 검증)](docs/supplement-report.md) · [PDF](docs/supplement-report.pdf) | 제출 이후 추가로 시험한 장애 전환·복구 결과 |

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 도구 | Cisco Packet Tracer 9.0 |
| 장비 | 라우터 6, 스위치 5, 멀티레이어 스위치 1, PC 7, 서버 3 |
| 라우팅 | EIGRP AS 100, OSPF Area 0, 경계 라우터(B)에서 상호 재분배, 정적 라우트 |
| 이중화 | HSRP (A1 Active / A2 Standby, VIP 192.168.100.254) |
| 터널 | GRE (C ↔ E, 10.10.10.0/24) |
| L2 | VLAN 10/20/30, 802.1Q 트렁크, Router-on-a-stick |
| 주소 서비스 | DHCP (라우터 E), 정적 NAT |
| 보안 | 확장 ACL로 FTP / WEB / ICMP 선택 차단 |

## 2. 토폴로지

![토폴로지](images/01-topology.png)

위 그림은 이 저장소의 `.pkt`와 같은 구성(G .2, D .72, F .3)입니다. 아래 다이어그램은 같은 구조를 텍스트로 다시 그린 것입니다.

```mermaid
flowchart LR
  subgraph HQ["서버 구간 192.168.100.0/24 · HSRP"]
    PC1["PC1 (A)<br/>.10"] --- SW1[Switch1]
    SV0["Server0 (A-S)<br/>.20 · HTTP/FTP"] --- SW1
    SW1 --- A1["A1 (R2901)<br/>.1 · prio 105"]
    SW1 --- A2["A2 (R2901)<br/>.2 · prio 100"]
  end
  subgraph ML["외부 사용자 구간 192.168.50.0/24"]
    MLS["Multilayer Switch<br/>6.6.6.1 / 192.168.50.1"] --- SW0[Switch0] --- PC0["PC0 (G)<br/>192.168.50.2"]
  end
  A1 -- "6.6.6.0/24" --- MLS
  A1 -- "1.1.1.0/24 Serial" --- B["B (R2901)<br/>EIGRP ↔ OSPF 재분배"]
  A2 -- "2.2.2.0/24 Serial" --- B
  B -- "3.3.3.0/24 Serial" --- C["C (R2811)<br/>Router-on-a-stick + GRE"]
  C -- "4.4.4.0/24 Serial" --- D["D (R2901)"]
  D -- "5.5.5.0/24 Serial" --- E["E (R2811)<br/>DHCP · NAT · ACL · GRE"]
  C -. "GRE Tunnel100<br/>10.10.10.0/24" .- E
  subgraph BR["SKT 본사 192.168.200.0/24 · VLAN"]
    C --- SW2[Switch2] --- SW3[Switch3]
    SW3 --- PC3["PC3 · VLAN10"]
    SW3 --- PC4["PC4 · VLAN20"]
    SW3 --- PC5["PC5 · VLAN30"]
    SW2 --- PC2["PC2 · VLAN20"]
    SW2 --- SV1["Server1 · VLAN30"]
  end
  subgraph REM["SKT 지사 172.30.100.0/24"]
    E --- SW4[Switch4] --- PC6["PC6 (DHCP)"]
    SW4 --- SV2["Server2 (C-S)<br/>NAT 5.5.5.5"]
  end
```

## 3. 주소 설계

### 3.1 장비 간 링크

| 구간 | 네트워크 | 양 끝 주소 |
|---|---|---|
| A1 – B | 1.1.1.0/24 (Serial) | A1 .1 / B .2 |
| A2 – B | 2.2.2.0/24 (Serial) | A2 .1 / B .2 |
| B – C | 3.3.3.0/24 (Serial) | B .1 / C .2 |
| C – D | 4.4.4.0/24 (Serial) | C .1 / D .2 |
| D – E | 5.5.5.0/24 (Serial) | D .1 / E .2 |
| A1 – 멀티레이어 SW | 6.6.6.0/24 (Ethernet) | 멀티레이어 SW .1 / A1 .2 |
| C – E GRE | 10.10.10.0/24 (Tunnel100) | C .1 / E .2 |

### 3.2 LAN / VLAN

| 영역 | 서브넷 | 게이트웨이 | 비고 |
|---|---|---|---|
| 서버 구간 | 192.168.100.0/24 | 192.168.100.254 (HSRP VIP) | PC1(A) .10, Server0(A-S) .20 |
| 외부 사용자 | 192.168.50.0/24 | 192.168.50.1 (멀티레이어 SW) | PC0(G) .2 |
| SKT 본사 VLAN 10 | 192.168.200.0/26 | 192.168.200.50 | PC3 |
| SKT 본사 VLAN 20 | 192.168.200.64/26 | 192.168.200.100 | PC2 .71, PC4 .72 |
| SKT 본사 VLAN 30 | 192.168.200.128/26 | 192.168.200.150 | PC5 .132, Server1 .131 |
| SKT 지사 | 172.30.100.0/24 | 172.30.100.1 (E) | DHCP, Server2(C-S) → NAT 5.5.5.5 |

## 4. 구축 단계별 정리

### 4.1 L2: VLAN과 트렁크
- Switch2와 Switch3 사이, Switch2와 라우터 C 사이를 트렁크로 구성했습니다.
- Switch2: Fa0/1·Fa0/2 트렁크, Fa0/3(Server1) VLAN 30, Fa0/4(PC2) VLAN 20
- Switch3: Fa0/1 트렁크, Fa0/2(PC5) VLAN 30, Fa0/3(PC4) VLAN 20, Fa0/4(PC3) VLAN 10
- 라우터 C의 `FastEthernet0/0`을 서브인터페이스 `.10/.20/.30`으로 나누고 `encapsulation dot1Q`로 VLAN 간 라우팅을 처리했습니다 (Router-on-a-stick).

### 4.2 라우팅: EIGRP + OSPF 상호 재분배
- **EIGRP AS 100**: A1, A2, B, 멀티레이어 SW
- **OSPF Area 0**: B, C, D, E (C의 VLAN 서브넷 3개 포함)
- 경계 라우터 **B**가 `redistribute ospf 1 metric ...`(EIGRP 쪽)과 `redistribute eigrp 100 subnets`(OSPF 쪽)를 모두 설정해 두 영역의 경로를 서로 전달합니다.
- 멀티레이어 스위치는 `ip routing`을 켜고 라우티드 포트(`no switchport`)로 EIGRP에 참여합니다.
- E에서 C 쪽 VLAN 서브넷(192.168.200.0/26 · 64/26 · 128/26)으로, C에서 172.30.100.0/24로 가는 **정적 경로의 next-hop을 GRE 터널 상대 주소**(10.10.10.x)로 지정했습니다.

### 4.3 게이트웨이 이중화: HSRP
- A1과 A2의 `Gi0/0`이 그룹 1의 VIP `192.168.100.254`를 공유합니다.
- A1 `standby 1 priority 105`, A2는 기본값 100이며 둘 다 `preempt`를 켰습니다. 우선순위가 높은 A1이 Active가 됩니다.
- 서버 구간의 PC·서버는 게이트웨이를 VIP로 지정해, 한쪽 라우터가 죽어도 설정을 바꾸지 않아도 됩니다.
- A1은 Serial로 B(1.1.1.0/24)와 6.6.6.0/24 쪽, A2는 별도 Serial(2.2.2.0/24)로 B와 연결되어 서버 구간에서 B로 가는 경로가 이중화됩니다.

### 4.4 GRE 터널
- C `Tunnel100` (10.10.10.1): source `Serial0/3/1`, destination `5.5.5.2`
- E `Tunnel100` (10.10.10.2): source `Serial0/3/0`, destination `4.4.4.1`
- MTU는 양쪽 모두 1476으로 낮춰 GRE 헤더 오버헤드를 반영했습니다.

> 참고: 이 터널은 GRE만 사용하며 IPsec 암호화는 적용하지 않았습니다. 경로를 분리한 사이트 간 사설 터널 구성입니다.

### 4.5 서비스: DHCP · NAT · 서버
- 라우터 E: `ip dhcp pool DHCP-alpha` (172.30.100.0/24, 게이트웨이 172.30.100.1, DNS 8.8.8.8)
- 정적 NAT: `ip nat inside source static 172.30.100.2 5.5.5.5` — 내부 서버(Server2)를 외부 주소 5.5.5.5로 노출 (`Fa0/0` inside, `Serial0/3/0` outside)
- Server0 / Server1 / Server2: HTTP·FTP 서비스 활성화. DNS·DHCP 서버 기능은 꺼져 있습니다.

### 4.6 접근 제어: 확장 ACL `ACL-TEST` (라우터 E)
Serial0/3/0 **in**, FastEthernet0/0 **out**에 적용했습니다.

| 순서 | 규칙 | 의도 |
|---|---|---|
| 1 | `deny tcp host 192.168.100.10 host 5.5.5.5 eq ftp` | A(PC1) → 외부 FTP 차단 |
| 2 | `deny tcp host 192.168.50.2 host 5.5.5.5 eq www` | G(PC0) → 외부 WEB 차단 |
| 3 | `deny icmp host 192.168.200.72 host 172.30.100.3` | D(PC4, VLAN20) → 지사 PC ping 차단 |
| 4 | `permit ip any any` | 나머지 트래픽 허용 |

## 5. 검증 결과 (팀 결과보고서 기준)

> 장비 설정은 각자 개인 파일로 진행했기 때문에, 이 저장소의 `.pkt`(직접 구성한 파일)와 보고서의 ACL·ping·WEB·FTP 시험 캡처(팀원의 파일 `ACL 110`에서 찍은 것)는 서로 다른 파일입니다. 그래서 시험 대상 IP가 서로 다릅니다.
>
> | 시험 대상 | 제출 보고서 표기 | 이 저장소의 `.pkt` |
> |---|---|---|
> | G | 192.168.50.10 | 192.168.50.2 |
> | D | 192.168.200.67 | 192.168.200.72 |
> | F | 172.30.100.11 | 172.30.100.3 |
> | ACL 이름 | `ACL 110` | `ACL-TEST` |
>
> 제출본은 HSRP 상태만 확인했고, 장애 전환 시험은 [보완 보고서](docs/supplement-report.md)에서 추가로 다뤘습니다.

| 시험 | 기대 | 결과 |
|---|---|---|
| G → C-S(5.5.5.5) ping | 응답 | 4/4 응답, 0% loss |
| D → F ping | 차단 | Destination host unreachable, 100% loss |
| `show standby brief` | A1 Active, A2 Standby | A1 priority 105 Active / A2 priority 100 Standby, VIP 공유 |
| A1 장애(`shutdown`) → 복구 (보완 보고서) | A2 승격 후 A1 복귀 | A2 Active 승격(ping 2회 손실), 복구 후 A1 Active 복귀. 전체 275 중 8 손실(3%) |
| G → 5.5.5.5 WEB | 차단 | Request Timeout |
| A → 5.5.5.5 FTP | 차단 | Timed out |
| A → 192.168.100.20 FTP (내부) | 허용 | Connected, 220 배너 |

## 6. 보고서 역할 분담

연결·라우팅·HSRP·ACL 설정은 각자 개인 파일로 구성했고, 보고서에서는 아래처럼 검증 영역을 나눠 정리했습니다.

| 담당 | 보고서에서 맡은 영역 |
|---|---|
| 송우진 | 전체 토폴로지, G·D 통신 테스트, ACL 설정 확인 |
| 변준혁 | HSRP 토폴로지, A1·A2 상태 확인 |
| 하태형 | WEB·FTP 허용/차단 테스트 |

## 7. 저장소 구성

```
.
├── README.md
├── portfolio-prep/
│   └── PORTFOLIO_BRIEF.md                          # 포트폴리오 제작 시 참고용 정리 문서 (AI에게 줄 때도 사용)
├── docs/
│   ├── submitted-report_network-lab.pdf            # 제출한 팀 결과보고서
│   ├── supplement-report.md                        # 보완 보고서 (HSRP 장애 전환)
│   └── supplement-report.pdf                       # 보완 보고서 PDF (캡처 포함)
├── images/                                         # 결과보고서 캡처 10장 + failover/ 시험 캡처 8장
├── topology/
│   └── SKT-Aleph_BJH_P1-0820ing-1VPNe_Final.pkt   # Packet Tracer 원본
└── configs/                                        # 장비별 running-config
    ├── router-A1_2901.cfg  router-A2_2901.cfg  router-B_2901.cfg
    ├── router-C_2811.cfg   router-D_2901.cfg   router-E_2811.cfg
    ├── multilayer-switch0_3560-24PS.cfg
    └── switch0..4_2960-24TT.cfg
```

## 8. 개선할 점

- GRE는 암호화되지 않으므로 IPsec(GRE over IPsec) 적용 시 실제 VPN에 가깝습니다.
- 모든 장비에서 `vty login`만 있고 비밀번호·SSH가 없습니다. enable secret과 SSH 접근 제한이 필요합니다.
- ACL이 `permit ip any any` 기반(블랙리스트)입니다. 실무에서는 필요한 서비스만 허용하는 화이트리스트가 안전합니다.
- HSRP 인증(`standby 1 authentication`)과 인터페이스 트래킹을 추가하면 Active 장애 감지가 더 정확해집니다.
- Server0~2의 FTP 계정이 기본 실습 값입니다. 운영 환경에서는 사용하면 안 됩니다.

## 9. 증빙 캡처

| 항목 | 캡처 |
|---|---|
| HSRP A1 (priority 105, Active) | ![](images/03-hsrp-A1-active.png) |
| HSRP A2 (priority 100, Standby) | ![](images/04-hsrp-A2-standby.png) |
| ACL 110 설정 | ![](images/05-acl-110.png) |
| G → 5.5.5.5 ping 성공 | ![](images/06-ping-G-to-CS-ok.png) |
| D → F ping 차단 | ![](images/07-ping-D-to-F-blocked.png) |
| G → 5.5.5.5 WEB 차단 | ![](images/08-web-G-to-CS-blocked.png) |
| A → 내부 FTP 허용 | ![](images/09-ftp-internal-allowed.png) |
| A → 5.5.5.5 FTP 차단 | ![](images/10-ftp-external-blocked.png) |
