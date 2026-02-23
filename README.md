# 🏋️ FreeForm BLE IMU Logger App

> ESP32 기반 IMU 센서 2개(FF_L, FF_R)로부터 BLE를 통해 실시간 동작 데이터를 수신·저장·업로드하는 Flutter 모바일 앱

---

## 📋 목차

- [프로젝트 개요](#-프로젝트-개요)
- [시스템 아키텍처](#-시스템-아키텍처)
- [기술 스택](#-기술-스택)
- [프로젝트 구조](#-프로젝트-구조)
- [각 모듈 상세 설명](#-각-모듈-상세-설명)
- [BLE 프로토콜 명세](#-ble-프로토콜-명세)
- [화면 흐름 (UI Flow)](#-화면-흐름-ui-flow)
- [데이터 흐름](#-데이터-흐름)
- [로컬 저장 구조](#-로컬-저장-구조)
- [환경 설정 및 실행](#-환경-설정-및-실행)
- [플랫폼별 설정](#-플랫폼별-설정)
- [테스트](#-테스트)
- [핵심 용어 정리](#-핵심-용어-정리)
- [트러블슈팅 FAQ](#-트러블슈팅-faq)
- [기여 방법](#-기여-방법)

---

## 🎯 프로젝트 개요

### 한 줄 요약
**프리웨이트 운동 시 양팔에 부착된 IMU 센서의 데이터를 블루투스로 수집하여 저장하는 앱**

### 상세 설명

```
 🏋️ 사용자
  ├── 왼팔: FF_L 센서 (ESP32) ─── BLE ───┐
  └── 오른팔: FF_R 센서 (ESP32) ── BLE ───┼──→ 📱 스마트폰 앱 ──→ 💾 로컬 저장 ──→ ☁️ 서버 업로드
```

- **FF_L** (FreeForm Left): 왼쪽 팔에 부착하는 IMU 센서 노드
- **FF_R** (FreeForm Right): 오른쪽 팔에 부착하는 IMU 센서 노드
- 각 센서는 **200Hz** (초당 200회)로 6축 IMU 데이터(가속도 3축 + 자이로 3축)를 측정
- 앱은 이 데이터를 실시간으로 수신하여 **바이너리 파일(.bin)** 로 저장
- 저장된 데이터는 나중에 **서버로 업로드** 가능

### 주요 기능

| 기능 | 설명 |
|------|------|
| 🔍 **BLE 스캔** | 주변의 FF_L, FF_R 센서를 자동으로 검색 |
| 🔗 **디바이스 연결** | 찾은 센서에 연결 (양쪽 동시 연결 지원) |
| 🔴 **실시간 녹화** | 연결 후 데이터 수신 시작, 실시간 통계 표시 |
| 💾 **로컬 저장** | 세션별 폴더에 L.bin, R.bin으로 원시 데이터 저장 |
| 📊 **통계 확인** | PPS(초당 패킷), 드랍률, 총 패킷 수 등 실시간 표시 |
| ☁️ **서버 업로드** | 저장된 세션을 서버에 업로드 |
| 🧪 **Mock 모드** | 실제 센서 없이 가짜 데이터로 테스트 가능 |
| ⚙️ **설정** | 서버 URL, 샘플링 속도, 스캔 타임아웃 조정 |

---

## 🏗️ 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                        Flutter App                               │
│                                                                   │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────────┐    │
│  │    UI     │◄──│  Application │◄──│        Data           │    │
│  │ (Screens  │    │  (Controllers│    │  (Repositories,      │    │
│  │  Widgets) │    │   Providers) │    │   BLE Clients, DB)   │    │
│  └──────────┘    └──────────────┘    └──────────────────────┘    │
│       │                │                       │                  │
│       │          ┌─────┴─────┐          ┌──────┴──────┐          │
│       │          │  Domain   │          │   External  │          │
│       │          │ (Models,  │          │ (BLE Radio, │          │
│       │          │  Session) │          │  SQLite DB, │          │
│       │          └───────────┘          │  File I/O,  │          │
│       │                                 │  HTTP API)  │          │
│       ▼                                 └─────────────┘          │
│  ┌─────────────────────────────────────┐                         │
│  │         Riverpod (상태 관리)          │                         │
│  │  모든 계층을 연결하는 의존성 주입 컨테이너  │                         │
│  └─────────────────────────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
```

### 아키텍처 원칙

1. **Feature-First 구조**: 기능별로 폴더를 나누어 관련 코드를 한 곳에 모음
2. **3계층 분리**: 각 기능마다 `domain` → `data` → `application` 계층으로 분리
3. **인터페이스 추상화**: `BleClient` 인터페이스로 실제/Mock 구현을 쉽게 교체
4. **Riverpod 의존성 주입**: 전역 상태와 의존성을 Provider로 관리

---

## 🛠️ 기술 스택

| 카테고리 | 라이브러리 | 역할 |
|----------|-----------|------|
| **프레임워크** | Flutter 3.41+ / Dart | 크로스플랫폼 모바일 앱 |
| **상태 관리** | `flutter_riverpod` | 전역 상태 관리 및 의존성 주입 |
| **BLE 통신** | `flutter_reactive_ble` | 블루투스 Low Energy 통신 |
| **로컬 DB** | `drift` + `sqlite3_flutter_libs` | SQLite 기반 세션 메타데이터 저장 |
| **HTTP** | `dio` | 서버 업로드 (multipart/form-data) |
| **권한** | `permission_handler` | BLE/위치 권한 요청 |
| **파일** | `path_provider` + `path` | 앱 문서 디렉토리 경로 관리 |
| **설정** | `shared_preferences` | 앱 설정값 로컬 저장 |
| **공유** | `share_plus` | 세션 데이터 외부 공유 |
| **로깅** | `logger` | 개발 중 디버그 로그 출력 |
| **UUID** | `uuid` | 세션 고유 ID 생성 |
| **시간** | `intl` | 날짜/시간 포맷팅 |

---

## 📁 프로젝트 구조

```
lib/
├── main.dart                              # 앱 진입점 (SharedPreferences 초기화 + Riverpod 설정)
├── app.dart                               # MaterialApp 설정 (다크 테마 + 라우팅)
│
├── core/                                  # ── 공통 유틸리티 ──
│   ├── constants/
│   │   ├── protocol.dart                  # BLE 프로토콜 상수 (명령어 코드, 패킷 크기)
│   │   └── uuids.dart                     # BLE UUID 상수 (서비스, 캐릭터리스틱)
│   ├── logging/
│   │   └── log.dart                       # 글로벌 Logger 인스턴스
│   └── utils/
│       ├── bytes.dart                     # 바이트 조작 유틸 (Little-Endian 읽기/쓰기)
│       └── time.dart                      # 시간 포맷팅 유틸 (Duration, DateTime)
│
├── features/                              # ── 주요 기능 모듈 ──
│   │
│   ├── ble/                               # 📡 BLE 기능
│   │   ├── domain/
│   │   │   ├── ble_client.dart            #   BleClient 추상 인터페이스
│   │   │   └── models.dart                #   BleDevice, NodeSide, BleAdapterState 등
│   │   ├── data/
│   │   │   ├── reactive_ble_client.dart   #   실제 BLE 구현 (flutter_reactive_ble)
│   │   │   └── mock_ble_client.dart       #   Mock BLE 구현 (가짜 데이터 생성)
│   │   └── application/
│   │       ├── ble_controller.dart        #   스캔/연결 상태 관리 (Riverpod)
│   │       └── packet_parser.dart         #   19바이트 패킷 파싱 + 시퀀스 추적
│   │
│   ├── session/                           # 📁 세션(측정 기록) 기능
│   │   ├── domain/
│   │   │   └── session.dart               #   Session 도메인 모델
│   │   ├── data/
│   │   │   ├── drift/
│   │   │   │   ├── tables.dart            #   Drift 테이블 정의 (Sessions, Devices)
│   │   │   │   ├── app_db.dart            #   Drift 데이터베이스 클래스
│   │   │   │   └── app_db.g.dart          #   Drift 코드 생성 파일
│   │   │   ├── session_file_writer.dart   #   L.bin/R.bin 바이너리 파일 기록
│   │   │   └── session_repository.dart    #   세션 CRUD + 파일시스템 관리
│   │   └── application/
│   │       └── session_controller.dart    #   세션 생명주기 관리 (시작→녹화→정지)
│   │
│   ├── settings/                          # ⚙️ 앱 설정 기능
│   │   ├── data/
│   │   │   └── settings_repository.dart   #   SharedPreferences 기반 설정 저장
│   │   └── application/
│   │       └── settings_controller.dart   #   설정 상태 관리 (Riverpod)
│   │
│   └── upload/                            # ☁️ 서버 업로드 기능
│       ├── data/
│       │   └── upload_repository.dart     #   Dio HTTP 멀티파트 업로드
│       └── application/
│           └── upload_controller.dart     #   업로드 상태 관리
│
└── ui/                                    # ── 사용자 인터페이스 ──
    ├── screens/
    │   ├── permissions_screen.dart         # 🔐 권한 확인 화면
    │   ├── devices_screen.dart            # 📡 디바이스 스캔/연결 화면
    │   ├── live_session_screen.dart        # 🔴 실시간 녹화 화면
    │   ├── sessions_screen.dart           # 📁 세션 목록 화면
    │   ├── session_detail_screen.dart     # 📊 세션 상세 + 업로드 화면
    │   └── settings_screen.dart           # ⚙️ 설정 화면
    └── widgets/
        ├── primary_button.dart            # 그라디언트 액션 버튼
        ├── metric_tile.dart               # 글래스모피즘 통계 타일
        └── device_card.dart               # BLE 디바이스 카드
```

---

## 📦 각 모듈 상세 설명

### 1. BLE 모듈 (`features/ble/`)

#### `BleClient` 인터페이스 (`domain/ble_client.dart`)

모든 BLE 동작의 **계약서**입니다. 실제 구현체와 Mock 구현체 모두 이 인터페이스를 따릅니다.

```dart
abstract class BleClient {
  Stream<BleAdapterState> get adapterState;  // 블루투스 온/오프 상태
  Stream<BleDevice> scanForDevices();         // 주변 센서 검색
  void stopScan();                            // 검색 중지
  Stream<BleConnectionState> connectToDevice(String deviceId);  // 연결
  Future<void> disconnect(String deviceId);   // 연결 해제
  Stream<Uint8List> subscribeToData(String deviceId);  // 데이터 수신 구독
  Future<void> writeCommand(String deviceId, Uint8List payload);  // 명령 전송
  Future<Uint8List> readMeta(String deviceId);  // 메타데이터 읽기
  void dispose();
}
```

#### `ReactiveBleClient` (`data/reactive_ble_client.dart`)
- `flutter_reactive_ble` 패키지를 감싸는 **실제 BLE 구현체**
- 실제 ESP32 센서와 통신할 때 사용

#### `MockBleClient` (`data/mock_ble_client.dart`)
- 센서 없이 테스트할 수 있는 **가짜 BLE 구현체**
- FF_L, FF_R 두 개의 가상 디바이스를 시뮬레이션
- **~200Hz**로 랜덤 IMU 데이터를 생성하고 **~1.5% 패킷 드랍** 시뮬레이션

#### `PacketParser` (`application/packet_parser.dart`)
- 수신된 바이트 스트림을 **19바이트 단위로 잘라서** IMU 패킷으로 변환
- 패킷이 잘려서 오거나 여러 개가 붙어서 오는 경우도 처리 (**버퍼 재조립**)

```dart
// 패킷 구조
class ImuPacket {
  final int nodeId;   // 0x4C='L', 0x52='R'
  final int seq;      // 순서 번호 (0~65535)
  final int tUs;      // 마이크로초 타임스탬프
  final int ax, ay, az;  // 가속도 (-32768 ~ 32767)
  final int gx, gy, gz;  // 각속도 (-32768 ~ 32767)
}
```

#### `SeqTracker` (`application/packet_parser.dart`)
- 패킷의 **순서 번호(seq)를 추적**하여 중간에 빠진 패킷(드랍)을 감지
- uint16 범위(0~65535) 순환도 처리

---

### 2. Session 모듈 (`features/session/`)

#### `Session` 도메인 모델 (`domain/session.dart`)

```dart
class Session {
  final String id;              // UUID (고유 식별자)
  final DateTime startedAt;     // 시작 시간
  final DateTime? endedAt;      // 종료 시간
  final String? deviceLeftId;   // 왼쪽 센서 ID
  final String? deviceRightId;  // 오른쪽 센서 ID
  final int packetsLeft;        // 왼쪽 수신 패킷 수
  final int packetsRight;       // 오른쪽 수신 패킷 수
  final int dropsLeft;          // 왼쪽 드랍 수
  final int dropsRight;         // 오른쪽 드랍 수
  final double estimatedHzLeft; // 왼쪽 추정 샘플링 속도
  final double estimatedHzRight;// 오른쪽 추정 샘플링 속도
  final String dirPath;         // 데이터 저장 디렉토리 경로
  final bool uploaded;          // 서버 업로드 완료 여부
  final String? uploadError;    // 업로드 에러 메시지
}
```

#### `SessionFileWriter` (`data/session_file_writer.dart`)
- 세션 디렉토리에 **L.bin**, **R.bin** 파일을 생성
- 수신된 원시 바이트를 **그대로 append** (변환 없이 원본 보존)

#### `SessionRepository` (`data/session_repository.dart`)
- 세션 생성: DB 레코드 + 디렉토리 + `session.json` 생성
- 세션 종료: DB에 통계 업데이트
- 세션 삭제: DB 레코드 + 파일 모두 삭제

#### `SessionController` (`application/session_controller.dart`)
세션의 전체 생명주기를 관리하는 **오케스트레이터**:

```
SessionPhase.idle → starting → recording → stopping → idle
```

1. **시작**: UUID 생성 → DB/파일 생성 → BLE 구독 시작 → START 명령 전송
2. **녹화**: 데이터 수신 → 파일 기록 → 패킷 파싱 → 통계 업데이트 (1초마다 PPS 계산)
3. **정지**: STOP 명령 전송 → 구독 해제 → 파일 닫기 → DB 통계 저장

---

### 3. Settings 모듈 (`features/settings/`)

| 설정 항목 | 기본값 | 설명 |
|-----------|--------|------|
| `serverBaseUrl` | `http://localhost:8080` | 업로드 서버 URL |
| `mockMode` | `true` | Mock 모드 활성화 여부 |
| `scanTimeoutSec` | `10` | BLE 스캔 타임아웃 (초) |
| `sampleRateHz` | `200` | 센서 샘플링 속도 요청값 (Hz) |

---

### 4. Upload 모듈 (`features/upload/`)

- `UploadRepository`: Dio를 사용하여 세션 데이터를 서버에 **multipart POST** 업로드
- 업로드 항목: `L.bin`, `R.bin`, `session.json`
- 업로드 성공/실패 시 DB의 `uploaded`, `uploadError` 필드 업데이트

---

## 📡 BLE 프로토콜 명세

### UUIDs

| 항목 | UUID | 설명 |
|------|------|------|
| **Service** | `a1b2c3d4-e5f6-47a8-9abc-1234567890ab` | FreeForm 서비스 |
| **DATA Char** | `a1b2c3d4-e5f6-47a8-9abc-1234567890cd` | IMU 데이터 (Notify) |
| **CMD Char** | `a1b2c3d4-e5f6-47a8-9abc-1234567890ef` | 명령 전송 (Write) |
| **META Char** | `a1b2c3d4-e5f6-47a8-9abc-123456789012` | 메타 정보 (Read) |

### 디바이스 이름

| 이름 | 설명 |
|------|------|
| `FF_L` | 왼쪽 노드 (Left) |
| `FF_R` | 오른쪽 노드 (Right) |

### IMU 데이터 패킷 (19 bytes)

```
Offset  Size  Type     Description
─────────────────────────────────────
  0      1    uint8    Node ID (0x4C='L', 0x52='R')
  1      2    uint16   Sequence Number (LE)
  3      4    uint32   Timestamp in μs (LE)
  7      2    int16    Accelerometer X (LE)
  9      2    int16    Accelerometer Y (LE)
 11      2    int16    Accelerometer Z (LE)
 13      2    int16    Gyroscope X (LE)
 15      2    int16    Gyroscope Y (LE)
 17      2    int16    Gyroscope Z (LE)
─────────────────────────────────────
Total: 19 bytes
```

> **LE** = Little-Endian (낮은 바이트가 먼저 오는 방식)

### 명령어 (CMD Characteristic)

| Opcode | 이름 | Payload | 설명 |
|--------|------|---------|------|
| `0x01` | START | 16바이트 Session UUID | 데이터 전송 시작 |
| `0x02` | STOP | 없음 | 데이터 전송 중지 |
| `0x03` | PING | 없음 | 연결 유지 확인 |
| `0x04` | SET_RATE | 2바이트 Hz (LE) | 샘플링 속도 변경 |

---

## 📱 화면 흐름 (UI Flow)

```
┌─────────────────────┐
│  🔐 Permissions     │  블루투스 & 위치 권한 확인
│     Screen          │  BLE 어댑터 상태 표시
│                     │  Mock 모드 표시
└────────┬────────────┘
         │ 권한 OK
         ▼
┌─────────────────────┐
│  📡 Devices         │  BLE 스캔 시작/정지
│     Screen          │  FF_L, FF_R 디바이스 카드 표시
│                     │  연결 상태 관리
│  ┌─────────────┐    │
│  │ Bottom Nav  │    │  Devices | Sessions | Settings
│  └─────────────┘    │
└────────┬────────────┘
         │ 양쪽 연결 완료 → "Start Session" 버튼
         ▼
┌─────────────────────┐
│  🔴 Live Session    │  실시간 녹화 화면
│     Screen          │  LEFT/RIGHT 각각의 PPS, 패킷수, 드랍률
│                     │  RAW IMU 값 실시간 표시
│                     │  세션 경과 시간
│                     │  "Stop Recording" 버튼
└────────┬────────────┘
         │ 녹화 종료
         ▼
┌─────────────────────┐     ┌─────────────────────┐
│  📁 Sessions        │────▶│  📊 Session Detail  │
│     Screen          │     │     Screen          │
│                     │     │                     │
│  세션 목록 (최신순)    │     │  세션 ID, 시간, 통계   │
│  각 세션의 패킷수,     │     │  LEFT/RIGHT 상세 통계  │
│  드랍률, 업로드 상태   │     │  파일 경로             │
│                     │     │  업로드/공유/삭제 버튼   │
└─────────────────────┘     └─────────────────────┘

┌─────────────────────┐
│  ⚙️ Settings        │  Mock 모드 ON/OFF 토글
│     Screen          │  서버 Base URL 입력
│                     │  스캔 타임아웃 슬라이더 (5~30초)
│                     │  샘플링 속도 슬라이더 (50~400Hz)
└─────────────────────┘
```

---

## 🔄 데이터 흐름

### 녹화 시 데이터 흐름 (상세)

```
ESP32 센서 (FF_L / FF_R)
    │
    │  BLE Notify (19-byte IMU packets)
    ▼
┌──────────────────────┐
│  BleClient           │  ReactiveBleClient 또는 MockBleClient
│  .subscribeToData()  │  → Stream<Uint8List>
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  SessionController   │  _handleData() 메서드
│  ._handleData()      │
│                      │
│  1. 📝 파일 기록      │──→ SessionFileWriter.appendLeft/Right()
│     (원시 바이트)      │     → L.bin / R.bin에 바이트 저장
│                      │
│  2. 🔍 패킷 파싱      │──→ PacketParser.parse()
│     (19바이트 → 구조체) │     → List<ImuPacket> 반환
│                      │
│  3. 📊 시퀀스 추적     │──→ SeqTracker.track(seq)
│     (드랍 감지)        │     → 빠진 번호 카운트
│                      │
│  4. 📈 실시간 통계     │──→ liveStatsProvider 업데이트
│     업데이트           │     → UI 자동 갱신
└──────────────────────┘
           │
           ▼
┌──────────────────────┐
│  UI (LiveSession)    │  MetricTile: PPS, 패킷수, 드랍률
│                      │  Raw IMU: ax ay az gx gy gz
└──────────────────────┘
```

### 세션 종료 후 저장 흐름

```
사용자: "Stop" 버튼 클릭
    │
    ▼
SessionController.stopSession()
    │
    ├── 1. STOP 명령을 양쪽 센서에 전송
    ├── 2. 데이터 구독 해제
    ├── 3. 파일 닫기 (flush + close)
    ├── 4. 통계 계산 (Hz 추정 = 총패킷 / 경과시간)
    └── 5. DB 업데이트 (Drift → SQLite)
              │
              ▼
         AppDb.updateSession()
         → endedAt, packetsLeft/Right, dropsLeft/Right,
           estimatedHzLeft/Right 저장
```

---

## 💾 로컬 저장 구조

### 파일 시스템

```
[앱 Documents 디렉토리]/
└── freeform/
    └── sessions/
        ├── {UUID-1}/
        │   ├── session.json      ← 세션 메타정보 (JSON)
        │   ├── L.bin             ← 왼쪽 센서 원시 데이터
        │   └── R.bin             ← 오른쪽 센서 원시 데이터
        ├── {UUID-2}/
        │   ├── session.json
        │   ├── L.bin
        │   └── R.bin
        └── ...
```

#### `session.json` 예시

```json
{
  "session_id": "a1b2c3d4-e5f6-47a8-9abc-1234567890ab",
  "started_at": "2026-02-24T14:30:00.000Z",
  "protocol_version": "1.0",
  "app_version": "1.0.0"
}
```

#### `.bin` 파일 포맷

```
19바이트 패킷이 연속으로 이어진 바이너리 파일

[Packet 0 (19B)][Packet 1 (19B)][Packet 2 (19B)]...

→ 파일 크기 / 19 = 총 패킷 수
→ 200Hz × 60초 = 12,000 패킷 = 228,000 bytes ≈ 228KB/분
```

### SQLite 데이터베이스 (Drift)

**Sessions 테이블**:

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | TEXT (PK) | UUID |
| `started_at` | DATETIME | 시작 시간 |
| `ended_at` | DATETIME? | 종료 시간 |
| `device_left_id` | TEXT? | 왼쪽 센서 BLE ID |
| `device_right_id` | TEXT? | 오른쪽 센서 BLE ID |
| `packets_left` | INT | 왼쪽 패킷 수 |
| `packets_right` | INT | 오른쪽 패킷 수 |
| `drops_left` | INT | 왼쪽 드랍 수 |
| `drops_right` | INT | 오른쪽 드랍 수 |
| `estimated_hz_left` | REAL | 왼쪽 추정 Hz |
| `estimated_hz_right` | REAL | 오른쪽 추정 Hz |
| `dir_path` | TEXT | 저장 디렉토리 경로 |
| `uploaded` | BOOL | 업로드 완료 여부 |
| `upload_error` | TEXT? | 업로드 에러 메시지 |

**Devices 테이블**:

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | TEXT (PK) | BLE 디바이스 ID |
| `name` | TEXT | 디바이스 이름 (FF_L/FF_R) |
| `last_seen` | DATETIME | 마지막 발견 시간 |
| `meta_json` | TEXT? | META 캐릭터리스틱 JSON |

---

## 🚀 환경 설정 및 실행

### 사전 요구사항

- **Flutter SDK** 3.41.0 이상 ([설치 가이드](https://docs.flutter.dev/get-started/install))
- **Android Studio** 또는 **VS Code** (Flutter 플러그인 설치)
- **Android 기기/에뮬레이터** (minSdk 21, Android 5.0+)
- 또는 **iOS 기기** (시뮬레이터에서는 BLE 사용 불가, Mock 모드만 가능)

### 설치 및 실행

```bash
# 1. 저장소 클론
git clone https://github.com/sejun42/FreeFormMobi-eApp.git
cd FreeFormMobi-eApp

# 2. 의존성 설치
flutter pub get

# 3. Flutter 환경 확인
flutter doctor

# 4. 앱 실행 (Mock 모드가 기본이므로 센서 없이 동작)
flutter run

# 5. (선택) 특정 디바이스에서 실행
flutter devices          # 연결된 디바이스 목록 확인
flutter run -d <device>  # 특정 디바이스에서 실행
```

### 빌드

```bash
# Android APK 빌드
flutter build apk --release

# Android App Bundle 빌드
flutter build appbundle --release

# iOS 빌드 (macOS에서만 가능)
flutter build ios --release
```

---

## 📲 플랫폼별 설정

### Android (`android/app/src/main/AndroidManifest.xml`)

```xml
<!-- Android 12+ (API 31+) -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

<!-- Android 11 이하 -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30" />

<!-- 인터넷 -->
<uses-permission android:name="android.permission.INTERNET" />
```

- **minSdk**: 21 (Android 5.0 Lollipop)
- **Package**: `com.freeform.freeform_ble_logger`

### iOS (`ios/Runner/Info.plist`)

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>FreeForm needs Bluetooth to connect to IMU sensor nodes...</string>
<key>NSBluetoothPeripheralUsageDescription</key>
<string>FreeForm uses Bluetooth to communicate with IMU sensor nodes.</string>
```

> ⚠️ **iOS 주의**: iOS 시뮬레이터에서는 BLE를 사용할 수 없습니다. **Mock 모드**로 테스트하세요.

---

## 🧪 테스트

```bash
# 전체 테스트 실행
flutter test

# 특정 파일 테스트
flutter test test/packet_parser_test.dart
flutter test test/session_file_writer_test.dart

# 정적 분석
flutter analyze
```

### 테스트 파일

| 파일 | 테스트 내용 |
|------|------------|
| `test/packet_parser_test.dart` | 19B 패킷 파싱, 연결 패킷 처리, 부분 패킷 재조립, 음수 int16, seq 순환 |
| `test/session_file_writer_test.dart` | 파일 생성, 데이터 append, 대용량 기록, 상태 관리 |
| `test/widget_test.dart` | 앱 시작 기본 테스트 |

---

## 📖 핵심 용어 정리

| 용어 | 의미 | 쉬운 설명 |
|------|------|----------|
| **IMU** | Inertial Measurement Unit | 가속도 + 자이로스코프 센서 |
| **BLE** | Bluetooth Low Energy | 저전력 블루투스 통신 |
| **PPS** | Packets Per Second | 1초에 받은 패킷 수 |
| **Drop Rate** | 패킷 유실률 | 전송 중 빠진 패킷의 비율 |
| **Sample Rate (Hz)** | 샘플링 속도 | 1초에 측정하는 횟수 (200Hz = 초당 200회) |
| **Sequence Number** | 순서 번호 | 패킷에 붙는 일련번호 (0~65535) |
| **Characteristic** | BLE 캐릭터리스틱 | BLE에서 데이터를 주고받는 채널 |
| **Notify** | BLE 알림 | 센서가 자동으로 데이터를 보내는 방식 |
| **Riverpod** | 상태 관리 프레임워크 | 앱의 데이터를 계층화하여 관리 |
| **Drift** | SQLite ORM | Dart 코드로 데이터베이스를 조작하는 도구 |
| **Provider** | 의존성 제공자 | 앱 전체에서 공유할 객체를 등록하는 곳 |
| **Mock** | 모의 객체 | 실제 대신 사용하는 가짜 구현체 |
| **Little-Endian** | 바이트 순서 | 낮은 바이트가 먼저 오는 방식 |
| **UUID** | 범용 고유 식별자 | 중복 없는 고유한 ID 문자열 |

---

## ❓ 트러블슈팅 FAQ

### Q: 앱 실행 시 센서가 안 보여요
**A**: 설정에서 **Mock 모드가 켜져 있는지** 확인하세요. Mock 모드가 켜져 있으면 실제 BLE 스캔을 하지 않고 가짜 디바이스를 보여줍니다. 실제 센서를 사용하려면 Mock 모드를 끄세요.

### Q: Android에서 BLE 스캔이 안 돼요
**A**: 다음을 확인하세요:
1. **블루투스**가 켜져 있는지
2. **위치 서비스**가 켜져 있는지 (Android에서 BLE 스캔에 필요)
3. 앱에 **블루투스 및 위치 권한**을 허용했는지

### Q: iOS 시뮬레이터에서 BLE가 안 돼요
**A**: iOS 시뮬레이터는 BLE를 지원하지 않습니다. **Mock 모드**를 사용하거나, **실제 iOS 기기**에서 테스트하세요.

### Q: 패킷 드랍률이 높아요
**A**: 다음을 시도하세요:
1. 센서와 스마트폰의 **거리를 줄이세요** (1~2m 이내 권장)
2. Wi-Fi, 다른 BLE 기기 등 **전파 간섭**을 줄이세요
3. 샘플링 속도를 **낮춰보세요** (200Hz → 100Hz)

### Q: `flutter pub get` 에러가 나요
**A**: Flutter SDK 버전을 확인하세요. `flutter --version`으로 3.41 이상인지 체크하세요.

---

## 🤝 기여 방법

### Git 브랜치 전략

```
main          ← 안정 버전
├── develop   ← 개발 통합 브랜치
│   ├── feature/ble-improvements    ← 기능 개발
│   ├── feature/upload-retry        ← 기능 개발
│   └── fix/packet-parser-edge-case ← 버그 수정
```

### 커밋 메시지 규칙

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
test: 테스트 추가/수정
chore: 빌드/설정 변경
```

### 코드 스타일

- **Dart 공식 스타일 가이드** 준수
- `flutter analyze` 통과 필수
- 새 기능 추가 시 **테스트 코드** 함께 작성

---

## 📄 라이센스

FreeForm 프로젝트 팀 내부용

---

*마지막 업데이트: 2026-02-24*
