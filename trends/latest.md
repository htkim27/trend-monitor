# RoboSpine 트렌드 모니터 · 2026-12-08 오전 (07:06 KST)
수집 58 (신규) · 판정 63 · 사건 32 (신규 32, 병합 2) · 버림 29 (off_topic 29, low_significance 0) · 대기 0

## 한눈에
- **[0.88] 다중 로봇 연속 하네스·EEP 프로토콜 'Genie Master-Harness' & [0.84] 개발 시점 코딩 에이전트 병렬 포크 'BennuFork' 공개** (양방향 실행 프로토콜과 에이전트-정책 공동 설계, 추론 시점 LLM 호출 없이 개발 시점 Sprout-and-Graft 병렬 포크로 제어기를 합성하는 새 하네스 패러다임 제시)
- **[0.80] 장시간 에이전트 로봇 맥락 인식 실패 복구 · [0.79] 계층적 메모리 점진 검색 'DrillMem' · [0.77] 오픈-엔디드 모션 제어 'SpecMotion' 공개** (실행 복구·메모리 분리·오픈-엔디드 액션 인터페이스에 더해 Unitree G1 기반 LLM 직접 제어 vs 코드 정책 vs PPO 분리 검증, AgentHOI, TRACE·CoRGI·월드모델 안전 필터까지 로봇 하네스 18편이 집중 발표)
- **[0.78] 장시간 휴머노이드 전신 조작 VLA·월드모델 하이브리드 'Ψ0.1'(최대 5분 자율 실행) & WAM 4종('Φ-WAM' · 'MaD-WAM' · 'DPC' · 'Frozen Eyes') 공개** (GRACE-VLA·물리 일관성 학습-프리 토큰 압축·AM-TEC·9.54M 초경량 산업 정책 LiteVA·MoE 백도어 RouteTrap까지 VLA·WAM 모델 연구 12편이 동시 축적됐으며, 실패 소스 0건으로 전 활성 소스 정상 수집)

## 로봇 하네스 · 아키텍처
- **[0.88] 다중 로봇 지속 작업용 임바디드 연속 하네스 'Genie Master-Harness'** ([arXiv](https://arxiv.org/abs/2612.06958)) — 환경과 과제가 계속 바뀌는 현장에서 다중 로봇의 지속적 작업을 뒷받침하는 연속 하네스 아키텍처를 제안했어요. 핵심인 EEP(Embodied Execution Protocol)는 역량 호출·정책 유도·물리 피드백·과제 연속성을 아우르는 양방향 인터페이스를 제공하며, 에이전트가 건네는 공간 단서와 객체 참조를 하위 정책이 직접 활용하도록 유도 인터페이스·시연 주석·정책 학습 입력을 공동 설계했어요. 범용 추론 에이전트와 반응형 조작 정책 사이의 표준 프로토콜과 공동 설계를 정면으로 다룬 핵심 연구예요.
- **[0.84] 개발 시점 코딩 에이전트 병렬 포크로 LLM-프리 로봇 정책을 합성하는 'BennuFork'** ([arXiv](https://arxiv.org/abs/2612.07080)) — 매 스텝 대형 모델을 호출해 추론 시점 연산을 소모하는 대신, 개발 시점에 코딩 에이전트 세션을 병렬로 분기해 LLM 없는 로봇 제어기를 작성하는 프레임워크예요. 핵심 프로토콜 'Sprout-and-Graft'는 과제당 장기 실행 트렁크 세션이 정체될 때 동결된 코드에서 서로 다른 브리프를 가진 새 에이전트(sprout)를 포크해 기존 결론을 검증 가능한 가설로 다루게 해요. 추론 지연·비용 없이 코딩 에이전트의 탐색 역량을 로봇 제어기로 전환하는 독창적인 하네스 패러다임을 보여줘요.
- **[0.80] 장시간 에이전트 로봇 맥락 인식 실패 복구 & [0.79] 계층적 메모리 점진 검색 'DrillMem'** ([Failure Recovery](https://arxiv.org/abs/2612.06597) · [DrillMem](https://arxiv.org/abs/2612.06747)) — **맥락 인식 실패 복구** 시스템은 VLM 태스크 플래닝·기호적 계획 검증·프리미티브 실행을 결합해 실패 시 수선·재계획·중단을 과제와 물리 상태 맥락에 따라 결정해요. **DrillMem**은 결정 모델 기반 점진 검색으로 메모리 탐색을 고비용 VLM 플래닝과 분리해, 키프레임 사전 압축의 정보 손실과 반복 VLM 호출 비용을 동시에 줄였어요.
- **[0.77] 오픈-엔디드 모션 제어 'SpecMotion' · [0.76] 고속 동역학 제어 방식 비교(Unitree G1) · [0.76] 프롬프트 기반 휴머노이드 'AgentHOI'** ([SpecMotion](https://arxiv.org/abs/2612.06860) · [Thinking Faster](https://arxiv.org/abs/2612.06920) · [AgentHOI](https://arxiv.org/abs/2612.07435v1)) — **SpecMotion**은 사전 정의 스킬과 고정 프로그램 인터페이스에 묶인 기존 RUA의 한계를 넘어 오픈-엔디드 모션 요구를 스스로 정식화·실행하는 방향을 다뤘어요. **Thinking Faster**는 시뮬레이션 Unitree G1 자전거 슬라럼 과제로 LLM의 고속 제어 한계를 속도와 동역학 접지로 분리해 직접 제어·Code as Policy·PPO를 비교했고, **AgentHOI**는 비지도 RL 기반 행동 파운데이션 모델(BFM)과 스킬 획득 에이전트를 결합해 제어기 재학습 없이 보상·목표·모션 프롬프트를 따르게 해요.
- **[0.74] VLA 온라인 실패 탐지 'TRACE' · [0.72] 월드모델 예측 안전 필터링 · [0.69] 충돌 회피 재계획 'CoRGI' · [0.67] 동결 VLA RL 토큰 'Sight-RLT'** ([TRACE](https://arxiv.org/abs/2612.06941) · [WM Safety Filter](https://arxiv.org/abs/2612.06735) · [CoRGI](https://arxiv.org/abs/2612.06850) · [Sight-RLT](https://arxiv.org/abs/2612.07033)) — 액션-투-액션 어텐션으로 청크 내·간 진화를 추적해 무거운 외부 VLM 없이 폐루프 실패를 탐지하는 **TRACE**, 생성형 행동 조건부 월드모델로 감사 가능한 사전 안전 검증을 오픈 컨텍스트로 확장한 **예측 안전 필터링**, 적응형 유도·Tail-to-Latent 초기화로 추론 시점 장애물을 피하는 **CoRGI**, 동결 VLA 은닉 풀링으로 경량 온라인 RL 제어 토큰을 뽑는 **Sight-RLT**가 동시 발표됐어요.
- **[0.73] 장시간 조작·메모리·안전·진단 하네스 6종 ('TempoLAM' · 'AutoStageRL' · '재귀적 자기개선 서베이' · 'DejaVenu' · 'AP-SysID' · '통증 메모리 안전')** ([TempoLAM](https://arxiv.org/abs/2612.07906v1) · [AutoStageRL](https://arxiv.org/abs/2612.06980) · [Self-Improvement Survey](https://arxiv.org/abs/2612.06775) · [DejaVenu](https://arxiv.org/abs/2612.06469) · [AP-SysID](https://arxiv.org/abs/2612.07122) · [Visual Harm](https://arxiv.org/abs/2612.06981)) — 이벤트 메모리와 다중 액션 청크 템포를 정렬하는 **TempoLAM**, 인간 영상 1편·VLM으로 다기종 장시간 RL을 분해 학습하는 **AutoStageRL**(`0.70`), 스킬 라이브러리·에이전트 작성 학습 코드의 실증 효과를 추적한 **임바디드 에이전트 재귀적 자기개선 서베이**(`0.70`), 특징 공간 동적 공간 메모리 **DejaVenu**(`0.68`), 6만 미만 파라미터 MLP로 마찰·질량 중심을 온라인 추정하는 **AP-SysID**(`0.64`), VLM 0~10 위험도·통증 메모리 기반 휴머노이드 안전 예측(`0.64`), VLN 정지 오류 진단 원장(`0.56`, [arXiv](https://arxiv.org/abs/2612.07064))이 함께 기록됐어요.

## 빅테크 · 연구 모델 실험
- **[0.78] 장시간 휴머노이드 전신 조작 조향 VLA·월드모델 하이브리드 'Ψ0.1'** ([arXiv](https://arxiv.org/abs/2612.06431)) — 실시간 액션 청크 예측에 강한 VLA와 도메인 외 일반화에 강한 월드모델의 장점을 결합한 휴머노이드 파운데이션 모델이에요. 시간 조건부 이미지 월드모델 예측기를 먼저 학습해 조향 가능성을 높였으며, 장시간 전신 이동-조작 과제에서 최대 5분간의 자율 실행을 달성했다고 보고해요. 추론 지연과 OOD 취약점 사이의 트레이드오프를 푸는 하이브리드 설계로 휴머노이드 장기 제어에 시사점이 커요.
- **[0.72] 차세대 월드 액션 모델 4종 ('Φ-WAM' · 'MaD-WAM' · 'DPC' · 'Frozen Eyes')** ([Φ-WAM](https://arxiv.org/abs/2612.06836) · [MaD-WAM](https://arxiv.org/abs/2612.07090) · [DPC](https://arxiv.org/abs/2612.07941v1) · [Frozen Eyes](https://arxiv.org/abs/2612.06637v1)) — 배경·조명 등 제어 무관 정보를 덜어내고 제어 핵심 상태 전이에 조건화한 **Φ-WAM**, 단일 트랜스포머 공유 예측기로 이산 비디오·액션 토큰을 양방향 완성하는 **MaD-WAM**, 비디오 생성 모델을 엔드투엔드 JEPA 월드모델로 전환하는 **Denoising Predictive Coding(DPC)**(`0.70`), 동결 시각 인코더 패치를 단일 192차원 상태로 압축해 고속 잠재 플래닝을 구현한 **Frozen Eyes**(`0.66`)가 나란히 공개됐어요.
- **[0.71] VLA 경량화·효율화·보안 연구 5종 ('GRACE-VLA' · '물리 일관성 토큰 압축' · 'AM-TEC' · 'LiteVA' · 'RouteTrap')** ([GRACE-VLA](https://arxiv.org/abs/2612.06802) · [Token Compression](https://arxiv.org/abs/2612.06518v1) · [AM-TEC](https://arxiv.org/abs/2612.07450v1) · [LiteVA](https://arxiv.org/abs/2612.07734v1) · [RouteTrap](https://arxiv.org/abs/2612.07000)) — 깊이 인코더·플로우 증류 없이 동결 VLM 위 3,000스텝 20스텝 FK 앵커로 접촉 조작을 유도하는 **GRACE-VLA**, 시각 현저성 대신 물리 일관성 기준으로 학습-프리 프루닝을 수행하는 **VLA 토큰 압축**(`0.68`), 다중 시점·촉각 토큰을 단계별로 선별 라우팅하는 **AM-TEC**(`0.67`), 자유 언어 대신 정규 태스크 ID를 써 9.54M 파라미터로 줄인 산업용 **LiteVA**(`0.65`), MoE VLA의 전문가 라우팅을 노리는 시각 백도어 **RouteTrap**(`0.63`)이 발표됐어요.
- **[0.63] 데이터·표현·전신 제어 모델 4종 ('STIER' · 'DOLA' · 'CURRY' · 'EleNav')** ([STIER](https://arxiv.org/abs/2612.07222) · [DOLA](https://arxiv.org/abs/2612.06391) · [CURRY](https://arxiv.org/abs/2612.06923) · [EleNav](https://arxiv.org/abs/2612.07016)) — 스테레오 기하 제약으로 1인칭 영상에서 메트릭 4D 손 동작을 복원하는 **STIER**, 연속 관측 임베딩 차이로 잠재 행동을 학습하는 **DOLA**(`0.62`), 1인칭 시각 조건부 잔차 학습으로 휴머노이드 접촉 타이밍을 맞추는 **CURRY**(`0.60`), 코드 월드모델로 엘리베이터 소셜 내비게이션을 제로샷 전이한 **EleNav**(`0.60`)가 원장에 기록됐어요.

## 로봇 플랫폼 · 미국/중국/한국/글로벌 깃헙 & SDK
- 이번 회차 신규 플랫폼·SDK 공식 릴리스 없음 (시뮬레이션 Unitree G1 활용 고속 동역학 제어 비교 연구는 로봇 하네스 섹션에 수록)

## 프론티어 모델 · 에이전트 (20% 슬라이스)
- 이번 회차 기준선(0.65) 이상 주요 프론티어 모델·에이전트 SDK 릴리스 없음
- (기준선 0.65 미만 참고: Hugging Face 공식 블로그 'Harness Adapters for All, Now!' `[0.55]` ([Hugging Face](https://huggingface.co/blog/harness-adapters-for-all)), Simon Willison의 Cohere Transcribe 2 오픈 음성 모델 공개 및 Claude Code Remote Control 원격 개발 사례 `[0.35]` ([Simon Willison](https://simonwillison.net/2026/Dec/7/transcribe-2)) 원장 아카이브 완료)

## 트렌드 · 평소 대비
- 급상승(24h vs 7d): 없음
- 하락/진정(24h vs 7d): 없음
- 새로 등장(24h vs 7d): 없음 (최근 7일 누적 사건 224건)
- 분야 비중(7일): 로봇 하네스 50.0% · 빅테크 모델 실험 28.6% · 플랫폼/SDK 12.9% · 프론티어 AI 8.5% (로보틱스 91.5% : 프론티어 AI 8.5%)

## 소스 점검
- 실패 소스 없음 (0건)
- 총 452건 조회, 신규 58건 추가, 중복 394건 제외(ID 375, 심해시 19), 만료 0건
