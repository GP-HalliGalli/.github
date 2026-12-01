
<div align="center">

# 🔔 HALLI GALLI

### Real-Time Multiplayer Card Game

**운영체제와 게임 팀 프로젝트**

동시성 제어 및 유한 자원 관리 기법을 활용한  
2~8인 실시간 멀티플레이어 카드 게임

<br>

![C++](https://img.shields.io/badge/C++-20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-222222?style=for-the-badge&logo=unity&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-2022-5C2D91?style=for-the-badge)
![TCP](https://img.shields.io/badge/TCP-IP-00897B?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-In_Development-F4B942?style=flat-square)
![Players](https://img.shields.io/badge/Players-2--8-172334?style=flat-square)

</div>

---

## 🍓 About the Project

HalliGalli는 기존 할리갈리의 게임 규칙을 변형하여
운영체제의 동시성 제어 및 스레드 동기화 기술을
실시간 멀티플레이어 게임 서버에 적용하는 프로젝트입니다.

여러 플레이어가 제한된 종 입력 권한을 두고
동시에 경쟁하는 환경에서 발생하는 동시성 문제를
재현하고 해결하는 것을 목표로 합니다.

## 🎮 Game Features

- 2~8인 실시간 멀티플레이어
- 과일 카드 공개 및 완성 세트 판정
- 복수 종 입력 권한 경쟁
- 입력 순위 기반 점수 시스템
- 서버 중심 게임 상태 관리
- 실시간 클라이언트 상태 동기화

## ⚙️ Core Technologies

| Technology | Purpose |
| :--- | :--- |
| Multithreading | 네트워크 요청 및 작업 병렬 처리 |
| Counting Semaphore | 제한된 종 입력 권한 및 대기열 관리 |
| Mutex | 공유 자원 및 임계 구역 보호 |
| Atomic | 독립 공유 카운터의 원자적 갱신 |
| Thread Pool | 워커 스레드 관리 및 재사용 |
| Producer-Consumer | 요청 수신과 처리 작업 분리 |
| Bounded Buffer | 제한된 요청 대기열 관리 |
| Condition Variable | 조건 기반 스레드 대기 |
| Event Ordering | 게임 이벤트 처리 순서 보장 |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Unity Client"] <-->|TCP / JSON| B["C++20 Game Server"]
    B --> C["Network Receiver"]
    C --> D["Bounded Event Queue"]
    D --> E["Worker Thread Pool"]
    E --> F["Event Sequencer"]
    F --> G["Game State Manager"]
    G --> H["Bell & Score Manager"]
    G --> I["Broadcast Manager"]
    G --> J["Experiment Logger"]
```

> 설계 단계의 시스템 구조이며 실제 구현 과정에서
> 세부 구조가 변경될 수 있습니다.

## 🔬 Research Objectives

- Race Condition 재현 및 해결
- Lost Update 및 중복 권한 소비 방지
- Semaphore 기반 유한 자원 관리 검증
- 단일 스레드와 멀티스레드 성능 비교
- Mutex와 Semaphore 기반 권한 관리 방식 비교
- 서버 처리량 및 지연시간 분석
- 동기화 비용 및 공유 자원 경쟁 분석

## 📂 Repositories

| Repository | Description | Technology |
| :--- | :--- | :--- |
| [HalliGalli-client](https://github.com/GP-HalliGalli/HalliGalli-client) | 게임 클라이언트 및 사용자 인터페이스 | Unity, C# |
| [HalliGalli-server](https://github.com/GP-HalliGalli/HalliGalli-server) | 게임 로직, 네트워크 및 동시성 제어 | C++20 |

## 📌 Development Workflow

```mermaid
flowchart LR
    A[Issue] --> B[Branch]
    B --> C[Implementation]
    C --> D[Test]
    D --> E[Pull Request]
    E --> F[Merge]
```

이슈 번호 기반으로 브랜치를 생성하고,
코드 리뷰 및 검증 후 기본 브랜치에 병합합니다.

| Type | Branch Example |
| :--- | :--- |
| Feat | `feat/6` |
| Fix | `fix/7` |
| Refactor | `refactor/8` |
| Test | `test/9` |
| Docs | `docs/10` |
| Chore | `chore/11` |
| Infra | `infra/12` |

## 🚀 Development Roadmap

- [x] 프로젝트 기획 및 시스템 설계
- [x] 클라이언트 및 서버 저장소 구성
- [x] C++20 개발 환경 구축
- [ ] 기본 게임 로직 구현
- [ ] 단일 스레드 기준 모델 구현
- [ ] TCP 네트워크 서버 구현
- [ ] 멀티스레드 및 동시성 제어
- [ ] Unity 클라이언트 연동
- [ ] 동시성 오류 재현 및 검증
- [ ] 서버 성능 비교 실험
- [ ] 프로젝트 최종 완성

---

<div align="center">

**GP-HalliGalli**

Operating Systems & Game Team Project

*From Game Rules to Concurrency Control*

</div>
