<div align="center">

# SPATIALINK

### Where Space Shapes Signal.

**Architecture · Wireless Communication · Spatial Computing**

<img src="docs/images/hero.svg" alt="Conceptual floor plan and radio signal visualization" width="100%" />

<sub>Concept illustration · 가상 평면 및 신호 표현</sub>

</div>

## Project Members

| 박하음 · Haeum Park | 이영준 · YoungJoon Lee |
| :---: | :---: |
| **Architecture** | **Computer Engineering** |
| Spatial & Visual Design | Engineering & Creative Technology |
| 공간 설계 · 조형 · 시각화 | 임베디드 · 소프트웨어 · 시스템 통합 |
| Pai Chai University | Pai Chai University |

## Design & Technology

| Design & Architecture | Engineering & Technology |
| :--- | :--- |
| ![Figma](https://img.shields.io/badge/Figma-30363D?style=flat-square&logo=figma&logoColor=white) | ![Python](https://img.shields.io/badge/Python-30363D?style=flat-square&logo=python&logoColor=white) |
| ![AutoCAD](https://img.shields.io/badge/AutoCAD-30363D?style=flat-square&logo=autocad&logoColor=white) | ![TypeScript](https://img.shields.io/badge/TypeScript-30363D?style=flat-square&logo=typescript&logoColor=white) |
| ![SketchUp](https://img.shields.io/badge/SketchUp-30363D?style=flat-square&logo=sketchup&logoColor=white) | ![C++](https://img.shields.io/badge/C%2B%2B-30363D?style=flat-square&logo=cplusplus&logoColor=white) |
| ![Illustrator](https://img.shields.io/badge/Illustrator-30363D?style=flat-square&logo=adobeillustrator&logoColor=white) | ![C](https://img.shields.io/badge/C-30363D?style=flat-square&logo=c&logoColor=white) |
| ![Rhino 3D](https://img.shields.io/badge/Rhino%203D-30363D?style=flat-square&logo=rhinoceros&logoColor=white) | ![Shell](https://img.shields.io/badge/Shell-30363D?style=flat-square&logo=gnubash&logoColor=white) |
|  | ![ESP32](https://img.shields.io/badge/ESP32-30363D?style=flat-square&logo=espressif&logoColor=white) |
|  | ![FastAPI](https://img.shields.io/badge/FastAPI-30363D?style=flat-square&logo=fastapi&logoColor=white) |
|  | ![React](https://img.shields.io/badge/React-30363D?style=flat-square&logo=react&logoColor=white) |
|  | ![SQLite](https://img.shields.io/badge/SQLite-30363D?style=flat-square&logo=sqlite&logoColor=white) |
|  | ![Vite](https://img.shields.io/badge/Vite-30363D?style=flat-square&logo=vite&logoColor=white) |
|  | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-30363D?style=flat-square&logo=githubactions&logoColor=white) |

*건축·디자인 도구는 활용 후보이며, 현재 구현 스택과 구분한다.*

## About

건축 평면 구성, 벽체·자재, 출입문 및 점유 조건과 실내 2.4 GHz Wi-Fi RSSI의 관계를 조사하는 융합 연구 플랫폼. 건축 공간 정보와 무선 관측값을 동일 좌표계에 연결하는 것을 목표로 한다.

배재대학교 캠퍼스는 1차 실증 후보지이며 공간 선정, 관리자 승인, 도면 확보 및 현장 측정은 미완료 상태다.

## Research Questions

- 벽체·개구부·자재 정보를 측정 좌표와 어떻게 연결할 것인가?
- AP 위치·채널·장치 방향을 통제할 때 공간 조건별 RSSI는 어떻게 달라지는가?
- 평면도 기반 시각화는 구역별 RSSI 표시보다 어떤 분석 정보를 제공하는가?
- 실측 확보 후 건축 정보 기반 예측 모델은 거리 기반 기준 모델보다 정확한가?

RSSI 차이만으로 자재의 고유 감쇠량이나 인과적 효과를 확정할 수 없다. 다중경로, 반사, 회절, 출력 변화 등을 고려한다.

## Research & Development Roles

| 박하음 — 건축 공간 연구 | 이영준 — 무선 시스템 개발 |
| :--- | :--- |
| 공간 조사 및 실증 후보 선정 | ESP32 Wi-Fi 스캔 펌웨어 |
| 축척 평면도·측정점 배치 | HTTP/JSON 데이터 수집 |
| 벽체·개구부·자재 분류 | FastAPI·SQLite API 및 저장 |
| 공간 조건 및 실험 시나리오 | React 콘솔·공간 데이터 연동 |
| 공간 UX·와이어프레임 | 통계 분석·CI/E2E 검증 |
| 건축적 결과 해석 | 무선 관측 및 데이터 검증 |

예정 역할을 포함한다. AI 시안을 개인의 실제 산출물로 표시하지 않으며, 논문 저자 및 기여도는 실제 연구 결과에 따라 기록한다.

## System Architecture

<img src="docs/images/workflow.svg" alt="Spatial data workflow" width="100%" />

ESP32 Scout 또는 가상 시뮬레이터 → HTTP/JSON → FastAPI → SQLite → React 콘솔. 실제 평면도 좌표·레이어 연동은 향후 개발 범위다.

## Implementation Status

| Component | Status |
| :--- | :--- |
| ESP32 2.4 GHz 스캔 | 시제품 코드 구현 · 실물 검증 대기 |
| FastAPI·SQLite | 구현 |
| React 현장 콘솔 | 구현 |
| 가상 Scout → 서버 → DB → API E2E | 기존 README 기준 GitHub Actions 통과 |
| 구역별 RSSI 등급 분류 | 구현 |
| 실제 평면도 좌표·공간 히트맵 | 미구현 |
| 자재·점유 조건별 감쇠 모델 | 미검증 |
| CAD/BIM 연동 | 장기 계획 |

현재 커버리지 비율은 측정 이력이 있는 구역별 최신 RSSI 중 -75 dBm 이상인 비율이며, 실제 면적 커버리지를 의미하지 않는다.

## Field Validation

1. 시설 및 네트워크 관리자 승인, 도면 이용 범위 확인
2. 도면 축척·원점·층·측정점·버전 기록
3. AP/BSSID·채널·장치 위치·방향 통제
4. 개방·벽체·출입문·칸막이·점유 조건별 반복 측정
5. 원시 데이터·측정 시각·출처 보존
6. RSSI 중앙값·변동성 분석 및 평면도 시각화
7. 실측 확보 후 예측 모델의 MAE/RMSE(dB) 비교

승인 전에는 가상 데이터로만 시연한다. 개인정보 및 허가되지 않은 네트워크 관측을 수집하지 않는다.

## Workspace Concept

![Existing workspace concept](docs/spatialink-workspace-concept.svg)

기존 저장소의 AI 작성 검토용 가상 시안. 실제 화면·실측값 또는 박하음이 승인한 산출물이 아니다.

## Quick Start

Unix 계열 셸, backend/.venv, frontend/node_modules 및 8000·5173 포트 필요.

```bash
./scripts/start-demo.sh
./scripts/simulate-demo.sh
./scripts/check-demo.sh
./scripts/stop-demo.sh
```

- Console: http://localhost:5173
- API: http://127.0.0.1:8000/docs
- E2E: `python scripts/e2e-smoke.py` (의존성 설치 후)

## Research Roadmap

| Phase | Milestone | Evidence |
| :--- | :--- | :--- |
| 0 | 소프트웨어 기반 | CI·테스트 근거 |
| 1 | 실증 준비 | 승인·도면 버전 |
| 2 | 공간 좌표 연동 | 실제 도면 위 관측점 |
| 3 | 공간 분석 UI | 작동 화면·사용자 검토 |
| 4 | RF 실측 | 원시값·변동성 보고 |
| 5 | 모델 평가 | 기준 모델 대비 정량 오차 |
| 6 | CAD/BIM 확장 | 별도 구현·검증 |

## Academic Research

**논문 가제:** 건축 공간 특성을 고려한 실내 Wi-Fi 신호 세기 측정 및 공간 시각화 시스템 설계와 구현

*Design and Implementation of an Indoor Wi-Fi Signal Strength Measurement and Spatial Visualization System Considering Architectural Characteristics*

차별화 후보: 건축 변수 기반 재현 가능한 측정 프로토콜, 공간 좌표와 관측값의 구조적 연계, 기준 모델 대비 예측 오차 검증. 실측 및 선행연구 비교 전에는 신규성과 성능 향상을 주장하지 않는다.

## Documentation

| Document | Focus |
| :--- | :--- |
| [Spatial analysis](docs/spatial-analysis.md) | 건축 변수와 측정 시나리오 |
| [Architecture](docs/architecture.md) | API·펌웨어·데이터 구조 |
| [Validation](docs/validation-plan.md) | 검증 범위 및 시험 조건 |
| [Design direction](docs/design-direction.md) | 공간 UI/UX |
| [Roadmap](docs/roadmap.md) | 단계별 목표 |
| [Project origins](docs/project-origins.md) | 기존 SiteLink 및 대회 이력 |

---
<div align="center">

**Haeum Park · YoungJoon Lee**  
Architecture × Computer Engineering  
Pai Chai University · 2026 — Present

</div>

---

[Detailed Research Documentation](docs/research-overview.md)
