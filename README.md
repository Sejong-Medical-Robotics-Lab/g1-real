# g1-real — G1 실기체 실습 도구

세종대 로봇 플랫폼 교육 프로그램 G1 휴머노이드 로테이션 주간(교재 ④ 6·7장)의 실기체 세션에서 쓰는 도구입니다. 시뮬레이션 실습 저장소 [g1-edu](https://github.com/Sejong-Medical-Robotics-Lab/g1-edu) 와 분리해 둔 이유는 g1-edu 의 `docs/real_robot.md` 에 있습니다.

> 실기체를 움직이는 코드입니다. 로봇을 행어에 거치하고, 멘토가 리모컨(비상 Damp)을 잡고 확인한 뒤에만 실행합니다.

## 파일

| 파일 | 역할 | 로봇에 명령을 보내는가 |
|---|---|---|
| `g1_real_sequence.py` | 교재 7장 과제 2(상체 모션 시퀀스)의 실기체 실행기. 설계 시트의 상체 동작 행을 `SEQUENCE` 에 옮겨 실행하며, 전이(Damp, 기립, 균형 진입)마다 멘토 확인을 거칩니다. 보행 명령은 없습니다. | 예 |
| `g1_real_monitor.py` | 관절 상태 모니터링 스테이션. `precheck`(조작 전 점검), `baseline`(기준선 저장), `watch`(기준선 대비 실시간 감시) 세 모드가 있습니다. | 아니오(읽기 전용) |

## 준비

- unitree_sdk2_python 을 설치합니다. g1-edu 와는 별개로 설치합니다.
- 실행 PC 를 로봇과 유선으로 연결하고(192.168.123.x 대역), 인터페이스 이름을 `ip addr` 로 확인합니다.
- 이 파일들은 g1-edu 저장소와 다른 폴더(예: `~/g1_real/`)에 둡니다.

## 사용 예

아래에서 `enp2s0` 은 로봇과 연결된 네트워크 인터페이스 이름입니다.

```bash
python3 g1_real_sequence.py --dry-run                        # 설계 리뷰(로봇 불필요)
python3 g1_real_sequence.py --iface enp2s0 --list-actions    # 실기체 동작 목록 대조
python3 g1_real_sequence.py --iface enp2s0 --operator 이름    # 본 실행(전이 포함)
python3 g1_real_sequence.py --iface enp2s0 --arm-only        # 멘토가 기립과 균형을 잡아 둔 상태에서 팔 동작만
```

```bash
python3 g1_real_monitor.py precheck --iface enp2s0
python3 g1_real_monitor.py baseline --iface enp2s0 --sec 15
python3 g1_real_monitor.py watch    --iface enp2s0 --focus 4 5 10 11
```

## 판본

2026-07-30 에 올린 최초 판입니다. 이후 실기체 실습에서 전이 호출 방식을 고친 판은 연구실 내부 저장소에 있습니다. SDK 버전에 따라 서비스 이름과 FSM 번호가 다를 수 있으므로, 실행 전에 `--dry-run` 과 `--list-actions` 로 먼저 대조합니다.
