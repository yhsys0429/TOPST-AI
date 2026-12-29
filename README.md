# TOPST-AI : 산업현장 안전 관제 시스템

Raspberry Pi 카메라에서 산업현장 영상을 수집하고, TOPST AI-G의 NPU로 **안전장구 미착용 및 화재·연기**를 검출하는 Edge AI 프로젝트입니다. TOPST D3-G의 관제 웹에서 카메라별 검출 결과와 상태를 확인하고, 위험 감지 시 기록을 저장하거나 경고 부저를 작동시킵니다.

- 개발 기간: 2026년 12월
- 프로젝트 형태: 서울기술교육센터 온디바이스 AI SW 개발 과정 팀 프로젝트
- 원본 팀 저장소: [Samana0104/TOPST-AI](https://github.com/Samana0104/TOPST-AI)
- 이 저장소는 개인 포트폴리오용 Fork입니다.

**[발표 자료 PDF](Docs/1조%20안전좋아.pdf) · [프로젝트 소개 및 시연 영상](Docs/TOPST-AI_소개.mp4)**

## 주요 구현 결과

| 항목 | 구현 내용 |
| --- | --- |
| 객체 검출 | 작업자·안전모·안전조끼 및 미착용, 화재·연기 검출 |
| 실시간 추론 | AI-G NPU에서 작업자 모델과 화재 모델을 한 프로세스에서 실행 |
| 다중 카메라 | 카메라 이름을 기준으로 자동 등록하고 카메라별 모델 활성화 설정 |
| 관제 웹 | 실시간 영상·검출 박스, FPS·추론 시간·수신 상태 표시 |
| 위험 알림 | 감지 기록 저장, Raspberry Pi GPIO 부저 연동 |

### 팀 성능 개선 결과

| 지표 | 개선 전 | 개선 후 | 변화 |
| --- | ---: | ---: | ---: |
| 추론 시간 | 65 ms | **25 ms** | 61.5% 감소 |
| 추론 처리량 | 21 FPS | **53 FPS** | 약 2.52배 향상 |

위 수치는 [팀 프로젝트 소개 영상](Docs/TOPST-AI_소개.mp4)에 기록된 성과입니다. NPU 추론 구조 개선에 따른 팀 전체 결과이며, 개인 단독 성과나 카메라 촬영부터 경보까지의 엔드투엔드 지연을 의미하지 않습니다. 다른 입력 조건 및 장비에서 동일한 성능을 보장하지 않습니다.

## 담당 역할

**유현 (@yhsys0429) — 프로젝트 기획·관제 UI 및 경고 기능 연동**

- 산업현장 감시 대상 및 요구사항 정의, 카메라별 감시 모드와 경고 표시 기준 정리
- 가상 카메라 영상을 이용한 MQTT 송신 및 관제 화면 검증
- 카메라별 영상·추론 결과 수신 상태, 감시 모드 및 위험 경고 표시 점검
- Raspberry Pi의 MQTT 수신 기반 화재·연기 경고 부저 연동 및 동작 확인
- 시험 항목 정리 및 시연 준비

| 팀 업무 분담 | 범위 |
| --- | --- |
| 기획 및 관제 UI | 요구사항, 가상 영상 시험, 카메라별 관제 상태·경고, 경고 기능 연동 |
| 모델 학습 | 데이터셋 정리, 모델 학습, 클래스별 성능 검증 |
| 보드·추론 아키텍처 | D3-G / AI-G 연동, 모델 변환 및 배포, NPU 추론 구조 |
| 서버·카메라 연동 | 카메라 노드, MQTT 수신, 감지 기록 관리 |

모델 학습 및 NPU 추론 구조 개선은 팀원이 담당한 영역과 협업 결과로 구분합니다.

## 시스템 구성

```text
Raspberry Pi / Windows PC
  USB 카메라 또는 가상 카메라
            │ JPEG (MQTT)
            ▼
       TOPST D3-G ───────────────► TOPST AI-G (NPU)
       MQTT 브로커                  ├─ 작업자 / PPE 모델
            ▲                       └─ 화재 / 연기 모델
            │ 검출 결과 JSON ◄────────────┘
            │
       ┌────┴────────────────┐
       ▼                     ▼
  관제 웹 / 감지 기록      Raspberry Pi
  영상·박스·상태 표시       화재·연기 경고 부저
```

| 장치 | 역할 |
| --- | --- |
| Raspberry Pi / Windows PC | 웹캠 또는 가상 카메라 영상 수집, JPEG 인코딩, MQTT 발행 |
| TOPST D3-G | MQTT 브로커, 카메라별 관제 웹, 결과 수신 및 이벤트 기록 |
| TOPST AI-G | NPU 기반 작업자·화재 모델 추론 및 결과 발행 |
| Raspberry Pi GPIO | 화재·연기 경고 메시지 수신 및 부저 동작 |

## 주요 기능 및 문제 해결

### 1. 다중 카메라 관제

- 카메라 이름만 지정하면 `topst/<name>/frame` 영상 토픽이 자동 구성됩니다.
- 결과 JSON의 `frame_topic`을 기준으로 해당 영상에 검출 박스와 모델 결과를 표시합니다.
- 카메라별 작업자·화재 감시 모드를 독립적으로 변경할 수 있습니다.
- 영상과 추론 결과의 수신 상태를 구분하고 수신 FPS·추론 시간을 표시합니다.

관련 코드: [카메라 송신](Client/main.py) · [관제 서버](D3G/server/app.py) · [MQTT 수신](D3G/server/mqtt_receiver.py)

### 2. 가상 카메라 기반 연동 검증

실제 카메라가 없어도 시간과 프레임 번호가 표시되는 테스트 영상을 전송합니다. 카메라 이름을 달리해 다중 영상 패널의 등록과 갱신을 확인할 수 있습니다.

이를 통해 카메라 장치 문제와 MQTT·관제 화면 연동 문제를 분리해 점검할 수 있습니다.

### 3. 화재·연기 경고 부저

| 문제 | 대응 |
| --- | --- |
| 카메라가 늘어날 때 경보 토픽을 직접 지정해야 하는 문제 | 카메라와 동일한 MQTT 설정 파일을 사용해 경보 구독 토픽 구성 |
| 오래된 경보나 중복 메시지에 의한 불필요한 동작 | 메시지 유형, 감지 시각, 순서 및 retain 여부 검사 |
| 해제 메시지가 유실되거나 연결이 중단되어 부저가 지속되는 문제 | 마지막 유효 경보 수신 후 2초 타임아웃 및 종료 시 부저 OFF 처리 |

카메라별 경보 상태를 유지하며 유효한 화재 경보가 남아 있을 때 부저를 동작시킵니다. 필요하면 여러 영상 토픽을 직접 지정해 구독할 수도 있습니다.

관련 코드: [buzzer.py](Client/buzzer/buzzer.py) · [실행 Makefile](Client/Makefile)

### 4. 산업용 영상검사 관련 기술 경험

- 팀에서 작업자 PPE 모델과 화재·연기 모델을 분리하여 두 가지 검출 목적에 적합한 결과를 발행했습니다.
- ONNX 모델을 NPU 실행용 모델로 변환하고 AI-G에 배포하는 흐름을 구성했습니다.
- NPU 추론 및 MQTT 기반 관제 시스템을 연결하여 실제 장비에서 영상, 검출 결과, 경고의 연동을 검토했습니다.

## 사용 기술

| 파트 | 기술 |
| --- | --- |
| Computer Vision | Python, OpenCV, JPEG, 객체 검출 |
| AI 모델 및 추론 | ONNX, TOPST Enlight SDK, AI-G NPU |
| 관제 시스템 | Python, FastAPI, SQLite, 웹 대시보드 |
| 메시지 통신 | MQTT, Mosquitto, Paho MQTT, JSON |
| 경고 장치 | Raspberry Pi, GPIO, gpiozero |
| 협업 및 개발 | Linux, Windows, Git, Make |

## 저장소 구성

| 경로 | 설명 |
| --- | --- |
| [Client/](Client/) | 웹캠·가상 카메라 영상 송신 및 경고 부저 |
| [D3G/](D3G/) | 관제 웹 및 MQTT 수신, 감지 기록 |
| [TOPST/](TOPST/) | NPU 추론, 모델별 설정 및 실행 |
| [Window/](Window/) | Windows 학습·모델 변환·배포 도구 |
| [Docs/](Docs/) | 발표 자료 및 프로젝트 소개 영상 |

## 실행 방법

<details>
<summary>장치별 실행 및 설정 안내</summary>

### D3-G 관제 서버

```bash
make -C D3G run
```

브라우저에서 `http://<D3-G IP>:8000/`을 열어 카메라 영상과 검출 결과를 확인합니다.

### Raspberry Pi 카메라

```bash
make -C Client run
make -C Client run NAME=camera2
```

브로커, 카메라 장치, 이름 및 송신 설정은 [Client/config.json](Client/config.json)에서 관리합니다. 서로 다른 카메라 이름을 사용하며, USB 장치 번호가 바뀌는 환경에서는 `/dev/v4l/by-id/`의 고정 경로를 사용할 수 있습니다.

### Raspberry Pi 경고 부저

```bash
make -C Client buzzer
```

첫 실행에 필요한 시스템 패키지와 GPIO 연결은 [Client/Makefile](Client/Makefile), [buzzer.py](Client/buzzer/buzzer.py)를 참고합니다. 기본 구독 대상은 카메라 설정의 영상 토픽입니다.

### AI-G 추론

AI-G 배포 폴더에서 실행합니다.

```bash
./run.sh
```

[TOPST/config.json](TOPST/config.json)의 `models` 항목에 설정된 작업자 모델과 화재 모델을 한 프로세스에서 로드합니다. Windows의 `Window/run.bat` 메뉴에서 export → convert → deploy 순으로 모델을 변환하고 배포할 수 있으며, 실제 배포 대상 폴더는 현재 설정과 일치해야 합니다.

### Windows 가상 카메라

`Client/` 폴더에서 실행합니다.

```bat
.\run.bat --camera-type virtual
.\run.bat --camera-type virtual --name camera2
```

### MQTT 주요 토픽

| 토픽 | 메시지 |
| --- | --- |
| `topst/<name>/frame` | 카메라 JPEG |
| `topst/ai-g/result` | 작업자 모델 검출 결과 JSON |
| `topst/ai-g-fire/result` | 화재 모델 검출 결과 JSON |
| `topst/inference/mode` | 카메라별 감시 모드 |
| `topst/<name>/frame/alert` | 화재·연기 경보 및 해제 |

</details>

## 검증 범위 및 개선 과제

- 팀 소개 영상의 NPU 성능 수치와 카메라 관제 웹의 수신 FPS는 서로 다른 지표입니다.
- 감지 기록의 클래스 및 저장 정책은 [event_store.py](D3G/server/event_store.py)의 현재 구현을 따릅니다. 추론 결과의 원본 프레임 식별자가 없어 저장 이미지와 추론 시점 사이에 차이가 발생할 수 있습니다.
- 실제 현장 장기 운용에 앞서 환경별 오검출·미검출, 전체 경고 지연시간, 통신 단절 및 재연결, 이벤트 저장 용량을 추가 검증할 필요가 있습니다.
