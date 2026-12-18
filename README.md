# Digital Twin

CARLA 자율주행 시뮬레이터, ROS 2 기반 차량 상태 데이터 송수신 및 CAN DBC 파일 구조를 학습하기 위한 디지털 트윈 실습 저장소입니다.

## 1. Project Overview

- **목적:** 차량 시뮬레이션 환경 제어 및 차량 상태 데이터 통신의 기본 구조 이해
- **개발 언어:** Python
- **시뮬레이션 환경:** CARLA
- **주요 기술:** CARLA Python API, ROS 2 (rclpy), Topic Communication, CAN DBC
- **프로젝트 구성:** 시뮬레이터 맵 전환 실습, ROS 2 Publisher/Subscriber 패키지, DBC 설정 예제

## 2. Key Features

- **CARLA Simulation**
  - Python API를 활용한 로컬 CARLA 서버 연결
  - `Town15` 월드 로드 및 맵 전환 확인
  - 차량 Spawn Point를 기준으로 상공 60 m에서 아래를 바라보도록 Spectator 시점 설정
- **ROS 2 Vehicle Data Communication**
  - `rclpy` 기반 차량 속도 Publisher 및 Subscriber 구현
  - 0–16.7 m/s 범위의 임의 차량 속도 데이터 생성
  - 0.05초 주기(20 Hz)의 `std_msgs/msg/Float32` 메시지 송신
  - `/vehicle/speed_mps` 토픽을 구독하여 m/s 단위 속도를 km/h로 변환 및 출력
- **CAN DBC Practice**
  - CAN 데이터베이스의 환경 변수 및 메시지·신호 관련 속성 정의 실습
  - 메시지 전송 주기, 전송 유형 및 신호 초기값 등 DBC 기본 속성 구성

### ROS 2 Communication

```text
VehicleSpeedPublisher
        │ Float32 (m/s), 20 Hz
        ▼
/vehicle/speed_mps
        │
        ▼
CarSpeedSubscriber
        │ m/s × 3.6
        ▼
Console Output (km/h)
```

속도 데이터는 Publisher 내부에서 임의로 생성하며, CARLA의 실제 차량 상태를 연동한 데이터는 아닙니다.

## 3. Source Code

| 구분 | 파일 | 내용 |
| --- | --- | --- |
| CARLA | [carla_map_change.py](carla_python_practice/carla_map_change.py) | 맵 전환 및 Spectator 시점 설정 실습 |
| ROS 2 Publisher | [publisher.py](lecture_ws/src/ros2_practice/ros2_practice/publisher.py) | 임의 차량 속도 생성 및 토픽 송신 |
| ROS 2 Subscriber | [subscriber.py](lecture_ws/src/ros2_practice/ros2_practice/subscriber.py) | 차량 속도 수신 및 단위 변환 |
| ROS 2 Package | [package.xml](lecture_ws/src/ros2_practice/package.xml), [setup.py](lecture_ws/src/ros2_practice/setup.py) | 패키지 의존성 및 실행 엔트리 포인트 설정 |
| ROS 2 Tests | [test/](lecture_ws/src/ros2_practice/test/) | 기본 저작권·코드 스타일·docstring 검사 |
| CAN Database | [DBC_Test.dbc](DBC_Test.dbc) | CAN DBC 환경 변수 및 속성 설정 예제 |

### ROS 2 Execution

ROS 2 및 colcon 환경을 설정한 후 저장소 루트에서 실행합니다.

```bash
cd lecture_ws
colcon build --packages-select ros2_practice
source install/setup.bash

# Terminal 1
ros2 run ros2_practice publisher
```

별도 터미널에서 동일한 ROS 2 환경과 Workspace를 활성화한 후 실행합니다.

```bash
source install/setup.bash
ros2 run ros2_practice subscriber
```

## 4. Development Notes

- CARLA 실습은 CARLA 서버와 호환되는 Python API가 필요합니다. 코드에서는 `127.0.0.1:2000` 및 `Town15`을 사용합니다.
- `carla_map_change.py`에는 조건문의 줄바꿈으로 인한 Python 구문 오류와 실행 진입점의 들여쓰기 문제가 있어 실행 전 수정이 필요합니다.
- ROS 2 패키지는 `ament_python`, `rclpy`, `std_msgs`를 사용합니다. CARLA와의 ROS 2 Bridge 또는 실제 CAN 데이터 연동은 현재 구현되어 있지 않습니다.
- DBC 파일에는 환경 변수 및 속성 정의가 포함되어 있으며, 실제 CAN 메시지(`BO_`) 및 신호(`SG_`) 정의는 추가해야 합니다.
- 저장소는 독립적인 기초 실습 예제로 구성되어 있으며, 통합 디지털 트윈 시스템과 실시간 차량 동기화는 후속 구현 범위입니다.
