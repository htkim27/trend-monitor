# 리딩 그룹 방향성 레이더 (Robotics & Frontier AI)
기준일: 2026-11-30 (매주 월요일 오전 자동 갱신)

## 그룹 간 공통 흐름
- **VLA·코드 하이브리드와 평가 하네스 표준화**: Ai2가 범용 VLA 시뮬레이션 평가 프레임워크(`vla-evaluation-harness`)를 공개하고(2026-11-27), 센스타임이 작업에 따라 VLA 동작 생성과 코드 제어를 선택하는 `SenseNova-RoboRSI-27B`를 내놓는 등(2026-11-30), 단일 VLA를 넘어 코드 제어·사전 예측 월드모델·표준 평가 하네스를 결합하는 흐름이 뚜렷해짐.
- **전신 텔레오퍼레이션·시뮬레이션 RL 오픈소스 경쟁 가속**: Unitree(`Embodied Avatar V3.0 Guardian`), LimX(`tron2_rl_lab`), Booster(`booster_teleop`), NVIDIA(`isaac-sim/AutoData`) 등 주요 하드웨어·플랫폼 진영이 저지연 텔레오퍼레이션과 Isaac Lab·MuJoCo 기반 RL 학습 파이프라인을 빠르게 공개 중 (2026-11-24~27).
- **에이전트 하네스·멀티 에이전트 실전 가이드 확산**: Hugging Face가 모델-하네스 맞춤 최적화(`Harness Adapters`, 11-20)와 멀티 에이전트 구축·평가 가이드(`Swarms, Flocks, Gangs`, 11-26)를, OpenAI가 `Codex 샌드박스` 격리 구조를(11-18) 공개하며 프론티어 에이전트 하네스 엔지니어링이 체계화됨.

## 주요 그룹별 현황
### Unitree Robotics (`lab:unitree`)
- **최근 공식 발표**: 실시간 전신 텔레오퍼레이션 `Embodied Avatar V3.0 Guardian` 공개(2026-11-27, [YouTube](https://www.youtube.com/watch?v=QfGNLCojRvM)), `unitree_rl_mjlab` 업데이트(2026-11-25, [GitHub](https://github.com/unitreerobotics/unitree_rl_mjlab)), `unitree_robotskills` 공개(2026-11-23, [GitHub](https://github.com/unitreerobotics/unitree_robotskills)).
- **읽히는 방향**: 외부 프론티어 모델 연결용 공식 스킬 하네스(`unitree_robotskills`)와 초저지연(최소 80ms)·고동기화(최대 99.8%) 텔레오퍼레이션 데이터 수집 파이프라인을 함께 구축하며 하드웨어+데이터+스킬 풀스택을 강화 중 (2026-11-27).

### Allen Institute for AI · Ai2 (`lab:allenai`)
- **최근 공식 발표**: 범용 VLA 시뮬레이션 평가 프레임워크 `vla-evaluation-harness` 공개(2026-11-27, [GitHub](https://github.com/allenai/vla-evaluation-harness)).
- **읽히는 방향**: 모델·벤치마크별로 파편화된 VLA 평가 파이프라인을 단일 오픈소스 하네스로 표준화하는 인프라 전략에 집중 (2026-11-27).

### NVIDIA Robotics (`lab:nvidia`)
- **최근 공식 발표**: Cosmos 3 Nano 로컬 Diffusers 구동 가이드(2026-11-25, [Blog](https://developer.nvidia.com/blog/how-to-run-nvidia-cosmos-3-on-local-ai-devices-using-hugging-face-diffusers)), HF × Isaac Lab + Newton Sim2Real 워크플로(2026-11-25, [HF Blog](https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance)), `isaac-sim/AutoData` 업데이트(2026-11-24, [GitHub](https://github.com/isaac-sim/AutoData)).
- **읽히는 방향**: 월드 모델(Cosmos 3) 온디바이스 경량 실행, Newton 물리 엔진·Isaac Lab 결합, 시뮬레이션 데이터 자동화(`AutoData`)로 Sim2Real 데이터 병목 해소를 추진 중 (2026-11-25).

### LimX · Booster · AgiBot · I2RT (`lab:limx`, `lab:booster`, `lab:agibot`, `lab:i2rt`)
- **최근 공식 발표**: LimX `tron2_rl_lab` 공개(2026-11-27, [GitHub](https://github.com/limxdynamics/tron1-rl-deploy-arm)), Booster `booster_teleop` 공개(2026-11-25, [GitHub](https://github.com/BoosterRobotics/booster_teleop)), AgiBot 미국 로보스토어 공식 유통 계약 보도(2026-11-24, [로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49767)), I2RT `i2rt` Python SDK 지속 업데이트(2026-11-25, [GitHub](https://github.com/i2rt-robotics/i2rt)).
- **읽히는 방향**: 중국 휴머노이드·양팔 진영이 Isaac Lab/MuJoCo RL 학습, 전신 텔레오퍼레이션, ONNX 경량 배포 스택을 오픈소스로 공개하면서 북미 유통망 확대까지 병행 중 (2026-11-27).

### Embodied 모델·월드모델 다변화 (SenseTime · Robbyant · NTT · XPENG)
- **최근 보도**: 센스타임 VLA·코드 하이브리드 `SenseNova-RoboRSI-27B`(2026-11-30, [로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49858)), 앤트그룹 로비앤트 공간 인식·자율주행 오픈소스 `LingBot-Map 2.0`/`LingBot-Navi`(2026-11-30, [로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49855)), 일본 NTT `Physics Control Adapter` 기반 영상 월드모델(2026-11-30, [로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49831)), 샤오펑 `VLA 3.0`(2026-11-27, [로봇신문](https://www.irobotnews.com/news/articleView.html?idxno=49826)).
- **읽히는 방향**: 단일 동작 생성을 넘어 코드 제어 전환, 공간 메모리 매핑, 물리 기반 사전 결과 예측으로 Embodied 모델의 모듈화가 빠르게 진전 중 (2026-11-30).

### Hugging Face · OpenAI · Google DeepMind (`lab:huggingface`, `lab:openai`, `lab:google_deepmind`)
- **최근 공식 발표**: Hugging Face `Swarms, Flocks, Gangs`(2026-11-26, [HF Blog](https://huggingface.co/blog/training-swarms)) 및 `Harness Adapters`(2026-11-20, [HF Blog](https://huggingface.co/blog/harness-adapters-at-scale)), OpenAI `Codex 샌드박스` 내부 격리 구조 공개(2026-11-18, [OpenAI](https://openai.com/index/inside-the-codex-sandbox)).
- **읽히는 방향**: 프론티어 에이전트 진영은 모델 자체 성능 외에 샌드박스 안전 경계, 모델별 하네스 어댑터, 멀티 에이전트 평가 체계로 무게중심을 확장 중 (2026-11-26).
