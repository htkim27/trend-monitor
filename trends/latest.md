# RoboSpine 트렌드 모니터 · 2026-12-04 오전 (07:08 KST)
수집 64 (신규) · 판정 64 · 사건 37 (신규 37, 기존 병합 0) · 버림 26 (off_topic 25, low_significance 1) · 대기 0

## 한눈에
- **[0.88] 제로샷 실행 런타임 하네스 'ANCHOR' · [0.85] RL 기반 오픈 로봇-유즈 에이전트 'Neso(4B·27B)' · [0.84] 즉각 반응·자가 조직화 'ReSOAR' · [0.82] 경량 VLM 계획기 온폴리시 증류(OPD) & 조합형 경험 그래프 'EmbodiEvo' 공개** (상태 추적·접지 검증·비가역 동작 실행의 런타임 분리, 외부 정책 없는 RL 직접 EEF 제어, MLLM 고지연 해소, 경험 그래프 자가 진화까지 로봇 하네스 핵심 축이 동시다발적으로 급상승)
- **[0.84] AllenAI 3D 이해·접지 오픈 VLM 'Molmo 3' (+vLLM 저장소) · [0.78] WAM 상상 사후학습(계층적 크레딧 할당) · [0.76] NVIDIA 추론형 내비게이션 'Alpamayo' & 인간 영상 월드모델 'RobotZero' 공개** (3D 공간 접지 오픈 VLM 백본과 추론 기반 로봇 이동 스택, 태스크 성공 중심 WAM 사후학습·임바디먼트 무관 월드 모델이 동시에 진전)
- **[0.80] RoboArena 3,879세션 저비용 VLM 심판 실증($0.00014, 일치율 77.5%) & 21종 오픈 모델 Code-as-Policy 배포 감사 · [0.74] LeRobot 자동 초기화 보드 'LeBox' · [0.72] 1,300달러 미만 11-DoF 핸드 'EXOperation' · [0.66] LimX Oli IsaacLab/MuJoCo 스택 공개** (프론티어 AI 0.65 이상 대형 공지는 없었으며, `arxiv_robot_harness` 1건 타임아웃 외 전 활성 소스 정상 수집)

## 로봇 하네스 · 아키텍처
- **[0.88] 제로샷 이동 조작·내비게이션용 전용 실행 런타임 하네스 'ANCHOR'** ([arXiv](https://arxiv.org/abs/2612.02981)) — 엔드투엔드 VLA가 의미 추론과 하드웨어 종속 제어를 얽어매어 환경·로봇 형태 변화에 취약하고, 기존 모듈형 도구 호출 에이전트도 텍스트 트랜스크립트 상태 추적·시각 접지 판단·비가역적 물리 동작 실행을 파운데이션 모델에 그대로 맡겨 불안정하다는 문제를 지적한 연구예요. ANCHOR는 이런 실행 책임(executive responsibilities)을 전용 런타임 하네스로 분리해 신뢰할 수 있는 제로샷 비전-언어 내비게이션과 모바일 매니퓰레이션을 구현했어요. 상태 관리·접지 검증·안전 실행을 모델 바깥의 런타임 하네스로 이관하는 아키텍처의 정석 레퍼런스예요.
- **[0.85] 강화학습으로 LLM의 폐루프 로봇-유즈 역량을 연 오픈 가중치 에이전트 'Neso'** ([arXiv](https://arxiv.org/abs/2612.02557)) — 태스크 지시, 시각 관측, 로봇 상태만으로 외부 액션 정책이나 전문가 시연 없이 말단장치(EEF) 명령을 직접 출력하는 4B·27B 오픈 가중치 로봇-유즈 에이전트(RUA) 제품군이에요. Neso-27B는 LIBERO-Spatial 시뮬레이션 상호작용을 통해 학습했으며, 트리 구조 커리큘럼과 검증 가능한 태스크 진척도를 활용하는 Neso-RL로 탐색 효율을 높였어요. 별도 VLA 없이 범용 LLM 자체에 폐루프 로봇-유즈 인터페이스를 RL로 이식하는 직접적인 하네스·모델 공동 설계 사례예요.
- **[0.84] 고지연 MLLM 도구 호출 로봇의 즉각 반응·자가 조직화 프레임워크 'ReSOAR'** ([arXiv](https://arxiv.org/abs/2612.02952)) — 도구 호출 기반 MLLM 에이전트 로봇이 의사결정당 수 초가 걸려 정지 명령에도 멈추지 못하고, 새 행동마다 코드나 학습 데이터를 추가해야 하는 한계를 겨냥한 전이 가능 프레임워크예요. ReSOAR는 사람 곁에서 작동하는 물리 로봇이 즉각적으로 반응하면서도 스스로 행동을 조직화·적응할 수 있도록 에이전트 제어 구조를 재설계했어요. 로봇 하네스의 핵심 난제인 비동기 반응성(concurrency)과 무학습 행동 확장성을 정면으로 다룬 연구예요.
- **[0.82] 물리 로봇 하네스용 경량 VLM 계획기의 온폴리시 증류(OPD) & 조합형 경험 그래프 'EmbodiEvo'** ([OPD](https://arxiv.org/abs/2612.03077) · [EmbodiEvo](https://arxiv.org/abs/2612.03276)) — 대형 VLM 호출 지연을 줄이기 위해 SFT 대신 온폴리시 증류(OPD)로 학생 모델의 오차 누적을 막으며 경량 계획기를 학습하는 물리 하네스 연구와, 실행 피드백으로 상호 의존적인 경험 및 경험 간 관계를 조합형 경험 그래프(Compositional Experience Graph)로 지속 진화시키는 임바디드 에이전트 자가 개선 프레임워크 **EmbodiEvo**가 함께 공개됐어요.
- **[0.80] RoboArena 3,879세션 저비용 VLM 심판 실증 & 오픈 가중치 21종 Code-as-Policy 배포 감사** ([Robot Arena Judge](https://arxiv.org/abs/2612.02846) · [CaP Audit](https://arxiv.org/abs/2612.02930)) — 공개 RoboArena 3,879개 세션 전체에서 두 시청 순서 진척도 채점을 적용한 저비용 VLM 심판이 인간 결정 투표와 77.5% 일치하면서 건당 0.00014달러로 평가 비용을 낮춘 실증 연구와, 0.6B~32B 오픈 가중치 모델 21종을 특권 포즈 API부터 센서 API까지 재실행해 성공률 리더보드가 가리는 배포 트레이드오프를 해부한 Code-as-Policy 감사가 발표됐어요.
- **[0.76] 무학습 실패 경보 평가 착시 해부 & VLA·WAM 핵심 스텝 교란·복구 분석** ([Failure Alarms](https://arxiv.org/abs/2612.02664) · [Which Steps Matter](https://arxiv.org/abs/2612.03212)) — 조기 종료 조작 벤치마크에서 에피소드 길이만으로 AUROC 0.997 이상이 나오는 무학습 런타임 실패 경보의 평가 착시를 규명한 감사 연구와, 짧은 수평 외란('Breaking') 및 단구간 잔차 RL 복구('Fixing')로 VLA·WAM 에피소드에서 실제로 중요한 스텝이 접촉 순간만은 아님을 검증한 분석이 공개됐어요.
- **[0.74] 동적 컴퓨트·추론·통신 최적화 3종 ('Scaling Gain Estimator' · 'AUC-CoT' · '언어 유도 비전 토큰 선별')** ([SGE](https://arxiv.org/abs/2612.02941) · [AUC-CoT](https://arxiv.org/abs/2612.03209) · [Split VLA](https://arxiv.org/abs/2612.03186)) — 스텝별 효용을 예측해 VLA 테스트타임 컴퓨트를 동적 배분하는 **Scaling Gain Estimator**, 액션 불확실성에 따라 CoT 추론 발동 여부를 제어하는 **AUC-CoT**, 로봇-엣지 분할 VLA 추론에서 언어 지시 관련 비전 토큰만 선별 전송해 통신량을 줄이는 기법이 발표됐어요.
- **[0.72] 계약 기반 페이즈 그래프 'Situated Learning' · 다중 VLA 백도어 'InterTrojan' · 온라인 카메라 보정 'RACE' · 언어 유도 이벤트 탐지** ([Situated Learning](https://arxiv.org/abs/2612.03264) · [InterTrojan](https://arxiv.org/abs/2612.03110) · [RACE](https://arxiv.org/abs/2612.02807) · [Event Detection](https://arxiv.org/abs/2612.03151)) — 단계 주석 없는 다중 시점 시연에서 계약(contract) 기반 페이즈 그래프를 추출하는 **Situated Learning**, 동료 로봇의 관절 동작을 시각 트리거로 악용하는 다중 에이전트 VLA 백도어 **InterTrojan**, 제어 이론 기반 실시간 온라인 카메라 내부 파라미터 보정 **RACE**, 멀티모달 대조 인코더 기반 다중 로봇 언어 유도 이벤트 탐지가 원장에 함께 기록됐어요.

## 빅테크 · 연구 모델 실험
- **[0.84] AllenAI, 3D 이해·접지 통합 오픈 VLM 'Molmo 3' 및 공식 vLLM 추론 저장소 공개** ([Hugging Face](https://huggingface.co/blog/allenai/molmo3) · [GitHub](https://github.com/allenai/molmo3-vllm)) — AllenAI(Ai2)가 Hugging Face 공식 블로그를 통해 3D 이해와 3D 접지(grounding) 역량을 갖춘 오픈 비전-언어 모델 **Molmo 3**를 공개하고, 고속 서빙용 공식 Python 저장소(`allenai/molmo3-vllm`)를 함께 올렸어요. 2D 포인트·바운딩박스를 넘어 3D 공간 이해와 접지를 오픈 VLM 백본에 통합해 로봇 인지 도구(perception-as-tools)와 오픈소스 로봇 하네스의 시각 선택지를 크게 넓혀줘요.
- **[0.78] 계층적 크레딧 할당 기반 WAM 상상 사후학습 & 인간 1인칭 영상 월드 모델 'RobotZero'** ([WAM Post-Training](https://arxiv.org/abs/2612.03011) · [RobotZero](https://arxiv.org/abs/2612.03019)) — 월드-액션 모델(WAM)이 생성하는 미래 상상을 단순 예측 정확도가 아니라 하위 태스크 성공 기준으로 계층적 크레딧 할당 사후학습하는 연구와, 인간 1인칭 영상의 관측·액션·접촉을 공유 표현으로 묶어 임바디먼트 무관 월드 모델을 학습하는 **RobotZero**가 발표됐어요.
- **[0.76] NVIDIA, 추론 기반 로봇 내비게이션 스택 'NVIDIA Alpamayo' 공식 공개** ([NVIDIA Blog](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo)) — NVIDIA 개발자 블로그를 통해 복잡한 환경에서 추론 모델이 태스크 의도와 맥락을 바탕으로 로봇의 이동을 이끄는 추론 기반 로봇 내비게이션 기술 **NVIDIA Alpamayo**가 소개됐어요. 단순 경로 추종을 넘어 추론형 파운데이션 모델을 이동 제어 스택에 결합하는 공식 행보예요.
- **[0.72] 고주파 포즈-렌치 이중 시스템 'SageVLA-D0' & 양손목 힘 잔차 보정 'SomaForce-Cross'** ([SageVLA-D0](https://arxiv.org/abs/2612.02556) · [SomaForce-Cross](https://arxiv.org/abs/2612.03218)) — 범용 VLA 계획기와 포즈-렌치 쌍 데이터로 사전학습한 고주파 상호작용 전문가를 비동기 결합한 덱스터러스 조작 프레임워크 **SageVLA-D0**, 그리고 양손목 힘·토크 이력의 방향·크기 의미 분포로 동결 휴머노이드 제어기를 잔차 보정하는 **SomaForce-Cross**가 공개됐어요.
- **[0.58] 추가 조작·휴머노이드 제어 연구 4종 ('안전 조건부 모션 트래킹' · 'R2RL' · 'BOLT' · 'VLM 의수 파지 정렬')** ([Safety Tracking](https://arxiv.org/abs/2612.03087) · [R2RL](https://arxiv.org/abs/2612.02847) · [BOLT](https://arxiv.org/abs/2612.03153) · [Prosthetic VLM](https://arxiv.org/abs/2612.02685)) — 강한 역학 가정 없이 외부 환경·주변 인원 충돌을 피하는 휴머노이드 안전 조건부 모션 트래킹, 단일 시연 재사용 교차 물체 접촉 조작 온라인 RL **R2RL**, 제어기 재학습 없는 이기종 로봇 행동 모드 학습 **BOLT**, 불확실성 인식 VLM 의미 추론 기반 반자율 의수 파지 정렬이 발표됐어요.

## 로봇 플랫폼 · 미국/중국/한국/글로벌 깃헙 & SDK
- **[0.74] LeRobot·SO-101용 자동 초기화·자동 채점 실물 평가 보드 'LeBox'** ([arXiv](https://arxiv.org/abs/2612.02474)) — 저비용 로봇 팔의 실물 정책 평가에서 사람 손으로 환경을 리셋하고 성공 여부를 채점하는 병목을 없애기 위해 설계된 오픈 태스크 보드예요. LeRobot 생태계와 SO-101 팔을 대상으로 환경이 스스로 초기화하고 채점하도록 만들어 인간 개입 없는 반복 실물 평가를 가능하게 해요.
- **[0.72] 시연·실행 통합 1,300달러 미만 11자유도 덱스터러스 핸드 'EXOperation' & 100태스크 벤치마크 'DexUnison'** ([EXOperation](https://arxiv.org/abs/2612.02910) · [DexUnison](https://arxiv.org/abs/2612.03165)) — 손당 1,300달러 미만의 완전 3D 프린팅 11-DoF 핸드를 중력 보상 팔에 달아 작업자가 서보 토크를 끄고 직접 착용해 안에서 움직이며 임바디먼트 격차 없이 시연을 수집하는 **EXOperation**과, 100개 테이블탑 덱스터러스 조작 태스크 시뮬레이션 벤치마크 및 자동 데이터 엔진 **DexUnison**이 공개됐어요.
- **[0.66] LimX Dynamics, Oli 휴머노이드용 공식 IsaacLab RL·MuJoCo 시뮬레이션 저장소 동시 공개** ([humanoid-rl-isaaclab](https://github.com/limxdynamics/humanoid-rl-isaaclab) · [humanoid-mujoco-sim](https://github.com/limxdynamics/humanoid-mujoco-sim)) — LimX Dynamics가 Oli 휴머노이드의 Isaac Sim 4.5 / Isaac Lab 기반 sim-to-real 보행 RL 저장소(`humanoid-rl-isaaclab`, ★4)와 제어기 테스트·sim2real 정책 검증용 MuJoCo 시뮬레이션 저장소(`humanoid-mujoco-sim`, ★13)를 나란히 공개했어요.
- **[0.62] 험지 휴머노이드 RGB-D 테스트타임 학습 'SplatSlopes' · 관절 물체 밀도 식별 'PIVOT' · Unitree 'unitree_rl_lab' 갱신** ([SplatSlopes](https://arxiv.org/abs/2612.03074) · [PIVOT](https://arxiv.org/abs/2612.02921) · [unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab)) — 실사형 RGB-D Real2Sim2Real 환경 생성 기반 휴머노이드 보행 테스트타임 학습 **SplatSlopes**, 관절형 물체의 부품별 부피·밀도 식별 시뮬레이션 에셋 기법 **PIVOT**, 그리고 Unitree 공식 IsaacLab RL 저장소(`unitree_rl_lab`, ★1,483) 최신 업데이트가 기록됐어요.

## 프론티어 모델 · 에이전트 (20% 슬라이스)
- 이번 회차 기준선(0.65) 이상 대형 프론티어 모델·에이전트 릴리스는 없었어요.
- (기준선 0.65 미만 참고: OpenAI 정적 평가·실시간 모니터링·적대적 감사 기반 정렬 측정 체계 공개 `[0.60]`, Hugging Face Hub 완전 통합 에이전트 평가 워크플로 공개 `[0.60]`, 온디바이스 Sub-1B 초경량 VLM 'VisionPsy2' 공개 `[0.56]` 원장 아카이브 완료)

## 트렌드 · 평소 대비
- 급상승(24h vs 7d): **Robot-Use Harness** (`+3.71건`, 실제 6건 vs 평소 2.29건) · 미할당 신규 토픽군 (`+6.39건`, 실제 8건 vs 평소 1.61건)
- 하락/진정(24h vs 7d): **Open VLA / World Models** (`-5.09건`, 실제 5건 vs 평소 10.09건)
- 새로 등장(24h vs 7d): 없음 (최근 7일 누적 사건 181건)
- 분야 비중(7일): 로봇 하네스 43.6% · 빅테크 모델 실험 29.3% · 플랫폼/SDK 20.4% · 프론티어 AI 6.6% (로보틱스 93.4% : 프론티어 AI 6.6%)

## 소스 점검
- 실패 소스 1건: `arxiv_robot_harness` (`HTTPSConnectionPool(host='export.arxiv.org', port=443): Read timed out. (read timeout=15)`, 연속 실패 1회)
- 총 423건 조회, 신규 64건 추가, 중복 359건 제외(ID 357, 심해시 2), 만료 0건
