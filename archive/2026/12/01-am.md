# RoboSpine 트렌드 모니터 · 2026-12-01 오전 (07:08 KST)
수집 112 (신규) · 판정 112 · 사건 48 (신규 48, 기존 병합 0) · 버림 64 (off_topic 57, low_significance 7) · 대기 0

## 한눈에
- **[0.84] MCP 기반 실패 복구 벤치마크 'LEAF' · [0.82] Lean 4 형식 검증 제어 'LEAP' · [0.80] 2인 플레이 하네스 고도화 'RALLY' 공개** (단일 MCP 인터페이스 위 실패 복구 측정, 실행 전 물리 타당성 형식 검증, 적대적·협력적 코드 정책 개선까지 로봇 하네스 핵심 논문 집중 발표)
- **[0.78] VLA·WAM·LLM 에이전트 통합 Elo 메타분석 · [0.76] 다회차 벤치마크 'RoboMite' · [0.72] 비동기 WAM 투기적 검증 'SAVE-WAM'** (서로 다른 벤치마크의 정책 진전 속도 비교, 교차 태스크 경험 축적 평가, 비동기 추론 오차 검증과 Mem-TTT·MotionMEM 메모리 연구 동시 확산)
- **[0.68] 2.4B 경량 단순 VLA 'CogACT2' · [0.60] AgiBot A3/A3U MuJoCo 4.0 시뮬레이터·모델 파일 · [0.58] UBTECH 'Walker S3' 발표** (VLA 경량화·단일 레이어 온라인 RL·3D 포즈 폐루프·힘 FiLM 조건화가 쏟아지며 `vla-models` 토픽 급상승 +7.69; 매월 1일 오전 `vt.py profile --apply` 완료)

## 로봇 하네스 · 아키텍처
- **[0.84] MCP 기반 에이전트·로봇 하네스 실패 복구 벤치마크 'LEAF' 공개** ([arXiv](https://arxiv.org/abs/2611.36670v1)) — 도구를 통해 지각·추론·행동하는 범용 멀티모달 에이전트(agent-as-policy)가 실제 자신의 실패를 인지하고 전략을 수정하는지 평가하는 벤치마크예요. 초기 전략을 맹목적으로 반복(리샘플링)해서는 풀 수 없는 숨겨진 함정(hidden traps)을 포함한 40개 조작 태스크로 구성해 단순 재시도와 진정한 실패 복구를 분리 측정해요. 특히 단일 MCP 인터페이스 위에서 에이전트와 로봇 하네스를 교체 가능하도록 설계되어 프론티어 모델 로봇 하네스의 검증·복구 능력을 평가하는 기준점이 돼요.
- **[0.82] LLM 에이전트가 Lean 4로 검증 가능한 행동 집합을 작성하는 'LEAP'** ([arXiv](https://arxiv.org/abs/2611.36564v1)) — VLA나 Code-as-Policies가 로봇에 실행해 보기 전까지 타당성을 알 수 없는 단일 행동만 생성하는 한계를 뒤집어, 먼저 물리적으로 타당한 모든 행동 집합을 형식 검증한 뒤 실행할 행동을 선택하는 프레임워크예요. 언어 모델 에이전트가 공유 물리 법칙 라이브러리 위에서 태스크의 실행 가능 집합을 Lean 4 액션 패밀리로 작성하며 목표·물리·임바디먼트를 분리해요. 실행 전 형식 검증으로 안전 경계와 물리적 타당성을 보장하는 차세대 로봇 하네스 패러다임이에요.
- **[0.80] 적대적·협력적 2인 게임으로 로봇 하네스 코드 정책을 고도화하는 'RALLY'** ([arXiv](https://arxiv.org/abs/2611.37676v1)) — 파운데이션 모델이 생성한 코드 정책을 주어진 태스크와 씬에서만 다듬으면 새로운 물체 위치·카메라 시점·배경에서 발생하는 실패가 배포 전까지 드러나지 않는 문제를 해결하는 하네스 비종속 프레임워크예요. 코치와 선수가 랠리하며 약점을 노출하고 스킬을 가르치듯 코드 정책 개선을 2인 게임(적대적·협력적 플레이)으로 구조화했어요. 프론티어 모델 기반 코드 생성 로봇 하네스의 강건성과 교차 태스크 일반화를 체계적으로 끌어올리는 아키텍처 제안이에요.
- **[0.78] VLA·WAM·LLM 에이전트 로봇 조작 벤치마크 통합 Elo 메타분석** ([arXiv](https://arxiv.org/abs/2611.37509v1)) — 구형 벤치마크는 포화되고 최신 벤치마크에서는 대부분 정책이 한 자릿수 점수에 머물러 서로 다른 벤치마크 간 비교가 불가능했던 문제를 공통 평가 정책을 연결고리로 삼아 단일 Elo 스케일로 통합한 메타분석이에요. 정책 역량과 태스크 난이도를 한 척도에 배치해 VLA·WAM·LLM 에이전트 하네스 간의 객관적 격차와 발전 속도를 추적할 수 있게 해줘요.
- **[0.76] 교차 태스크 의존성·다회차 에이전틱 로봇 조작 벤치마크 'RoboMite'** ([arXiv](https://arxiv.org/abs/2611.37041v1)) — 기존 조작 벤치마크가 독립된 단일 에피소드만 평가해 누적 경험 활용 능력을 측정하지 못했던 공백을 메우기 위해, 후속 태스크가 이전 태스크에서 획득·생성한 정보에 의존하는 다회차 상호의존 조작 과제로 구성된 벤치마크예요. 장기 메모리와 세션 간 레슨 축적을 다루는 에이전틱 로봇 하네스의 실전 역량을 평가하는 데 적합해요.
- **[0.72] 비동기 월드-액션 모델(WAM)용 환경 피드백 투기적 행동 검증 'SAVE-WAM'** ([arXiv](https://arxiv.org/abs/2611.36361v1)) — 대형 생성형 로봇 정책이 지연 시간을 줄이기 위해 비동기 추론을 도입할 때 이전 예측이 끝나기 전 과거 관측으로 다음 행동을 생성하며 생기는 개루프 오차 누적(generation discrepancy)을 해결했어요. 실행 중인 환경에서 들어오는 최신 관측 피드백으로 투기적으로 생성된 행동을 검증해 비동기 추론의 궤적 이탈을 막아줘요.
- **[0.68] 물리 상호작용 5단계 실패 귀인 VLA 평가 프레임워크 'PACE-Bench'** ([arXiv](https://arxiv.org/abs/2611.36256v1)) — 폐루프 VLA 실행을 APPROACH(접근), CONTACT(접촉), GRASP(파지), STABLE HOLD(안정 유지), GOAL COMPLETION(목표 달성) 5개 물리 단계로 매핑해 단계별 실패 귀인과 모델 간 성능 격차 분해를 지원해요.
- **[0.64] VLA·WAM 에피소드 메모리 3종 ('Mem-TTT' · 'WAM 내생/외생 메모리' · 'MotionMEM')** ([Mem-TTT](https://arxiv.org/abs/2611.35793) · [WAM Memory](https://arxiv.org/abs/2611.35690) · [MotionMEM](https://arxiv.org/abs/2611.36715v1)) — **Mem-TTT**는 병렬 시각·행동 스트림을 짧은 윈도우 고속 가중치 인코더로 접어 사전학습 VLA에 플러그인하는 회상 지도 TTT 메모리 뱅크예요. 함께 발표된 **WAM 내생·외생 메모리**는 돌발 이벤트 포착과 내용 기반 장기 기억을 다루고, **MotionMEM**은 동결 비디오 VAE로 윈도우 변화를 단일 모션 토큰으로 압축해 희소 프레임 메모리의 공백을 메워요.
- **[0.64] 장기 조작 분기·전환 제어 & 엣지 지연 실측 ('Stage-Aware VLA' · 'Boundary Fragility' · 'SmolVLA Jetson Orin Nano' · 'SPELL')** ([Stage-Aware](https://arxiv.org/abs/2611.37013v1) · [Boundary Fragility](https://arxiv.org/abs/2611.35684) · [SmolVLA](https://arxiv.org/abs/2611.36267v1) · [SPELL](https://arxiv.org/abs/2611.37211v1)) — **Boundary Fragility**는 액션 청크 실패가 균일한 시간 드리프트가 아니라 접촉 경계·의사결정 분기점에서 집중됨을 규명했고, **Stage-Aware Coordination**은 장기 VLA의 단계 전환 검증('When to switch') 병목을 다뤘어요. **SmolVLA Jetson Orin Nano 분석**은 HTTP 원격 추론 환경 50에피소드 기준 최적화의 폐루프 전이를 실측했으며, **SPELL**은 개별 스킬 LoRA를 메타 네트워크로 가중치 공간에서 동적 조합해요.
- **[0.52] 3D 지각 도구·동결 정책 잔차 적응 ('S3-SLAM' · 'Perceptive SONIC' · 'GeoAlign' · 'GROW')** ([S3-SLAM](https://arxiv.org/abs/2611.35174) · [Perceptive SONIC](https://arxiv.org/abs/2611.35752) · [GeoAlign](https://arxiv.org/abs/2611.35867) · [GROW](https://arxiv.org/abs/2611.36825v1)) — UniDepthV2와 VGGT를 학습 없이 결합한 단안 3DGS SLAM(**S3-SLAM**), VGGT 특징을 실시간 경량 기하 토크나이저로 증류한 **GeoAlign**, 동결 SONIC 행동 파운데이션 모델의 지형 잔차 적응(**Perceptive SONIC**), 키프레임 스킬 증분 장기 그라운딩(**GROW**)이 함께 공개됐어요.

## 빅테크 · 연구 모델 실험
- **[0.68] 2.4B 경량 단순 아키텍처 범용 VLA 모델 'CogACT2' 공개** ([arXiv](https://arxiv.org/abs/2611.37948v1)) — 복잡한 사전지식과 구조가 늘어나는 최근 VLA 흐름과 반대로, VLM과 액션 트랜스포머를 결합한 총 2.4B 매개변수의 의도적으로 단순한 구조와 이기종 데이터 사전학습만으로 강한 범용 조작 성능을 끌어냈어요. 2.4B급 경량 크기에서도 범용성을 확보하려는 접근은 로봇 하네스의 고속 하위 VLA 폴리시 후보로 실용성이 높아요.
- **[0.58] VLA 온라인 강화학습 단일 레이어 업데이트 & 무로봇 분산 사후학습 ('Single-Layer RL' · 'SteerUMI' · 'AAPT')** ([Single-Layer RL](https://arxiv.org/abs/2611.37735v1) · [SteerUMI](https://arxiv.org/abs/2611.35507) · [AAPT](https://arxiv.org/abs/2611.35161)) — 사전학습 VLA의 온라인 RL에서 액션 분포가 변해도 단일 레이어만 업데이트하면 충분함을 보인 계층별 분석과, 휴대용 UMI 기기에서 인간-정책 불일치로 취약 영역 시연을 유도하는 무로봇 사후학습(**SteerUMI**), 6-DoF 파지 후보 가능성을 판정하는 평가형 사전학습(**AAPT**)이 나란히 발표됐어요.
- **[0.58] 정량 3D 포즈 폐루프·물리 역학 정렬 월드모델·힘/촉각 결합 ('Metric-VLA' · 'GroundedDream' · 'MXI-ReTac' · 'Force FiLM')** ([Metric-VLA](https://arxiv.org/abs/2611.37830v1) · [GroundedDream](https://arxiv.org/abs/2611.36926v1) · [MXI-ReTac](https://arxiv.org/abs/2611.37034v1) · [Force FiLM](https://arxiv.org/abs/2611.36786v1)) — 자연어 정량 지시("오른쪽으로 10cm")를 3D 객체 목표 포즈 폐루프로 연결한 **Metric-VLA**, 픽셀 대신 예측 잠재 공간 크리틱으로 비디오 월드모델의 다중 청크 물리 역학을 정렬하는 **GroundedDream**, 중첩 계획 불일치로 액션 청크 실행 중 촉각 보정을 학습하는 **MXI-ReTac**, 단순 상태 입력 시 힘 신호를 무시하는 VLA에 FiLM 조건화로 접촉력 한계를 결합한 실증 연구가 공개됐어요.
- **[0.52] 전이학습 232편 서베이·휴머노이드 전신 정책·3D/토큰화 개선 연구** ([Transfer Survey](https://arxiv.org/abs/2611.35605) · [ALV](https://arxiv.org/abs/2611.37854v1) · [VIRGO](https://arxiv.org/abs/2611.35328) · [Models Matter](https://arxiv.org/abs/2611.35929) · [SAGE-3D](https://arxiv.org/abs/2611.36815v1) · [ROAM](https://www.irobotnews.com/news/articleView.html?idxno=49860)) — 2026년 11월까지 232편을 정리한 로봇 전이학습 서베이와 22개 초정밀 접촉 삽입 태스크 2년 실증(**Models Matter**), 행동→언어→시각 역순 학습 휴머노이드 **ALV**, 무텔레옵 전신 상호작용 **VIRGO**, ETH 취리히·애플의 알프스 10km 4족 자율주행 **ROAM** 등이 발표됐어요. 이 밖에 **SAGE-3D**·**SGMR**·**CarryQ**·**AngularFM**·**CoDex**·**HumiAct**·**IMPEL**·마스크 유도 잠재 증류 등 VLA 표현·제어 개선 논문이 대거 축적됐어요.

## 로봇 플랫폼 · 미국/중국/한국/글로벌 깃헙 & SDK
- **[0.60] AgiBot(智元), A3/A3U MuJoCo 4.0 시뮬레이터 및 공식 로봇 모델 파일 공개** ([aimrt_mujoco_sim_a3](https://github.com/AgibotTech/aimrt_mujoco_sim_a3) · [A3-A3U-robot-model](https://github.com/AgibotTech/A3-A3U-robot-model)) — AgiBot 공식 GitHub에서 자사 A3/A3U 로봇을 MuJoCo 4.0 시뮬레이터에서 구동하는 C++ 리포지토리 `aimrt_mujoco_sim_a3`와 공식 모델 파일 저장소 `A3-A3U-robot-model`(★22)을 연이어 공개했어요. 신규 하드웨어 라인업의 시뮬레이션·모델 에셋을 오픈소스로 풀어 외부 연구·하네스 테스트 진입 장벽을 낮추고 있어요.
- **[0.58] 유비테크(UBTECH), 공장용 휴머노이드 신제품 '워커(Walker) S3' 발표** ([로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49873)) — 중국 유비테크가 경량화 본체와 모션 제어·비전·배터리 시스템을 업그레이드한 산업용 휴머노이드 신제품 '워커 S3'를 발표했어요. 키 174cm, 무게 59.3kg 사양에 최대 8시간 연속 작동과 30초 핫스왑 듀얼 배터리 교체를 지원해 공장 현장 장시간 운용 스펙을 구체화했어요.
- **[0.52] 시뮬레이션 씬·합성 데이터 인프라 4종 ('RoboHome' · 'SciGenesis' · 'ZEGO' · 'EgoMirror')** ([RoboHome](https://arxiv.org/abs/2611.37700v1) · [SciGenesis](https://arxiv.org/abs/2611.36784v1) · [ZEGO](https://arxiv.org/abs/2611.37282v1) · [EgoMirror](https://arxiv.org/abs/2611.35934)) — 실제 주택 평면도에서 장기 로코-매니퓰레이션 씬과 궤적을 자동 생성하는 **RoboHome**, 웨트랩용 500개 과학 기기 시뮬레이션 라이브러리 **SciGenesis**, 웹 영상 1인칭 조작 데이터셋 **ZEGO**, 인간 1인칭 영상을 로봇 헤드·손목 다중 시점 시연으로 변환하는 **EgoMirror**가 공개됐어요.
- **[0.45] 엔젤로보틱스, 온보드 로봇 제어 엔진 플랫폼 '포스(phorce)' 정식 출시** ([로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49864)) — 엔젤로보틱스가 여러 액추에이터 모듈을 하나로 묶어 로봇 전체 움직임을 제어하는 물리지능 플랫폼 '포스(phorce)'를 정식 출시하며 개방형 제어 생태계 확장에 나섰어요.

## 프론티어 모델 · 에이전트 (20% 슬라이스)
- 브리핑 기준선(0.65) 이상 신규 사건 없음. (기준선 미만 참고: NVIDIA 공식 개발자 블로그의 NeMo Gym·NeMo RL 기반 Nemotron 3.5 Super VL 컴퓨터 유즈 에이전트 사후학습 가이드 `[0.52]` 원장 아카이브 완료)

## 트렌드 · 평소 대비
- 급상승(24h vs 7d): `vla-models` (최근 24h 13건 vs 평소 기대 5.31건, 초과 **+7.69건**, 비중 변화 +29.6%p)
- 새로 등장(24h vs 7d): 없음 (최근 7일 누적 사건 117건)
- 분야 비중(7일): 로봇 하네스 34.2% · 빅테크 모델 실험 31.6% · 플랫폼/SDK 27.4% · 프론티어 AI 6.8% (로보틱스 93.2% : 프론티어 AI 6.8%)

## 소스 점검
- 실패 소스 없음 (0건)
- 활성 소스 수집 성공 (총 636건 조회, 신규 112건 추가, 중복 524건 제외(ID 523, 심해시 1), 만료 0건)
- 매월 1일 정기 적중률 재측정(`vt.py profile --apply`) 완료: `mit_csail`·`therobotreport`·`robohub`·`irobotnews_all`·`naver_d2` → `dormant`, `ieee_spectrum_robotics`·`hn_algolia_robotics` → `standby` 전환
