ThingsBoard 사용법을 순서대로 자세히 설명해 드릴게요. 이 가이드는 ThingsBoard **CE(Community Edition) 버전을 기준으로 웹 UI를 통해 기본적인 IoT 프로젝트를 구성하는 방법**에 초점을 맞춥니다.

ThingsBoard는 서버에 설치되어 있다고 가정합니다. (설치 방법에 대한 내용은 별도로 다룹니다.)

-----

### 1단계: ThingsBoard 설치 및 접속 (전제 조건)

먼저 ThingsBoard 서버가 구동 중이어야 합니다.

  * ThingsBoard 서버가 설치된 IP 주소나 도메인으로 접속합니다. (예: `http://your_thingsboard_ip:8080`)
  * 기본 관리자 계정으로 로그인합니다:
      * **사용자 이름:** `sysadmin@thingsboard.org`
      * **비밀번호:** `sysadmin`
  * **⚠️ 중요:** 로그인 후 `sysadmin` 계정의 비밀번호를 **반드시 변경**하세요\! 또한, 보안을 위해 `Tenant Administrator` 계정을 생성하여 사용하는 것을 권장합니다. 이 가이드에서는 `Tenant Administrator` 계정으로 진행한다고 가정합니다.

\`
*A screenshot or illustration of the ThingsBoard login page, then a simple dashboard with a greeting for 'sysadmin', and a highlighted prompt to change the password.*

-----

### 2단계: 테넌트(Tenant) 및 사용자(User) 생성 (선택 사항이지만 권장)

`sysadmin` 계정은 시스템 전체 관리자입니다. 실제 IoT 프로젝트는 `Tenant Administrator` 계정에서 관리하는 것이 일반적입니다.

1.  **테넌트 생성:**
      * `sysadmin`으로 로그인 후 왼쪽 메뉴에서 **"Tenants"** 클릭.
      * 오른쪽 하단의 **"+"** 버튼 클릭.
      * 테넌트 이름 입력 (예: `MySmartHomeTenant`), 필요하면 다른 정보 입력 후 **"Add"** 클릭.
2.  **테넌트 관리자 생성:**
      * 생성된 테넌트를 클릭한 후 상단의 **"Manage tenant administrators"** 클릭.
      * 오른쪽 하단의 **"+"** 버튼 클릭.
      * 이메일 주소 (예: `user@mysmarthome.com`), 비밀번호 등을 입력 후 **"Add"** 클릭.
      * 생성된 관리자 계정으로 ThingsBoard에 다시 로그인합니다. (이제 모든 작업은 이 `Tenant Administrator` 계정에서 진행됩니다.)

\`
*A visual flow of creating a Tenant and then adding a Tenant Administrator within the ThingsBoard UI, showing relevant buttons and input fields.*

-----

### 3단계: 장치(Device) 프로비저닝 (ThingsBoard에 IoT 장치 등록)

IoT 장치에서 데이터를 ThingsBoard로 보내려면, 먼저 ThingsBoard에 해당 장치를 등록해야 합니다.

1.  **"Devices"** 메뉴로 이동 (왼쪽 메뉴).
2.  오른쪽 하단의 **"+"** 버튼 클릭 후 **"Add new device"** 선택.
3.  **이름(Name)** 입력 (예: `LivingRoomTempSensor`).
4.  **장치 유형(Type)** 입력 (예: `TemperatureSensor` - 필요시 새로 생성).
5.  **레이블(Label)** 입력 (선택 사항).
6.  **"Add"** 클릭.
7.  생성된 장치를 클릭하고, **"Copy access token"** 아이콘을 클릭하여 **Access Token**을 복사합니다. 이 토큰은 장치에서 ThingsBoard로 데이터를 보낼 때 인증에 사용됩니다.

\`
*A visual representation of the device creation process: navigating to 'Devices', clicking '+', filling out device name/type, and then a clear callout for 'Copy access token' from the created device's details.*

-----

### 4단계: 장치에서 데이터 전송 (코드 예시)

실제 IoT 장치(라즈베리 파이, ESP32 등)에서 ThingsBoard로 데이터를 보내는 코드입니다. 여기서는 **MQTT 프로토콜**을 사용한 Python 예시를 보여드립니다.

```python
import paho.mqtt.client as mqtt
import json
import time
import random

THINGSBOARD_HOST = 'your_thingsboard_ip' # ThingsBoard 서버 IP 주소
THINGSBOARD_PORT = 1883                  # 기본 MQTT 포트
ACCESS_TOKEN = 'YOUR_DEVICE_ACCESS_TOKEN' # 위에서 복사한 Access Token

# MQTT 클라이언트 생성
client = mqtt.Client()

# ThingsBoard에 연결
client.username_pw_set(ACCESS_TOKEN) # Access Token을 사용자 이름으로 사용
client.connect(THINGSBOARD_HOST, THINGSBOARD_PORT, 60)
client.loop_start() # 백그라운드에서 MQTT 메시지 처리 시작

try:
    while True:
        temperature = random.uniform(20.0, 30.0) # 임의의 온도 데이터 생성
        humidity = random.uniform(40.0, 70.0)   # 임의의 습도 데이터 생성

        # JSON 형식으로 원격 측정 데이터 구성
        telemetry = {
            "temperature": temperature,
            "humidity": humidity
        }

        # telemetry 토픽으로 데이터 발행
        client.publish("v1/devices/me/telemetry", json.dumps(telemetry))
        print(f"Sent: {json.dumps(telemetry)}")

        time.sleep(5) # 5초마다 데이터 전송

except KeyboardInterrupt:
    client.loop_stop()
    client.disconnect()
    print("Disconnected from ThingsBoard")

```

  * **`YOUR_DEVICE_ACCESS_TOKEN`** 부분을 3단계에서 복사한 토큰으로 교체하세요.
  * **`your_thingsboard_ip`** 부분을 실제 ThingsBoard 서버의 IP 주소로 교체하세요.
  * 이 코드를 실행하면, 5초마다 임의의 온도와 습도 데이터가 ThingsBoard로 전송됩니다.

\`
*A stylized representation of the Python code snippet for sending MQTT data to ThingsBoard, possibly embedded within a terminal window graphic. No need to show the full code, just the idea of code sending data.*

-----

### 5단계: 수신된 데이터 확인

장치에서 데이터가 전송되기 시작하면 ThingsBoard에서 이를 확인할 수 있습니다.

1.  **"Devices"** 메뉴로 이동.
2.  데이터를 보낸 장치(예: `LivingRoomTempSensor`)를 클릭.
3.  상단 탭 중 \*\*"Latest Telemetry"\*\*를 클릭.
      * 여기서 장치에서 보내는 최신 데이터(온도, 습도 등)를 확인할 수 있습니다. 데이터가 실시간으로 업데이트됩니다.

\`
*A screenshot or illustration of the 'Latest Telemetry' tab within a device's detail page in ThingsBoard, showing 'temperature' and 'humidity' values being updated.*

-----

### 6단계: 룰 체인(Rule Chain) 생성 및 설정 (자동화)

이제 데이터를 기반으로 자동화를 구성해 봅시다. 여기서는 "온도가 25도를 초과하면 알림을 생성하는 룰 체인"을 만들어 보겠습니다.

1.  **"Rule Chains"** 메뉴로 이동 (왼쪽 메뉴).
2.  오른쪽 하단의 **"+"** 버튼 클릭 후 **"Create new rule chain"** 선택.
3.  **이름(Name)** 입력 (예: `HighTempAlert`).
4.  **"Add"** 클릭 후 생성된 룰 체인을 클릭하여 편집기로 들어갑니다.

**룰 체인 구성:**

1.  **"Input" 노드 (기본으로 존재):** 메시지의 시작점입니다.
      * 'message type'이 \*\*"Telemetry"\*\*로 설정되어 있는지 확인합니다. (기본 설정)
2.  **"Filter" 노드 추가 (Script Filter):**
      * 오른쪽 팔레트에서 **"Script Filter"** 노드를 끌어와 **"Input" 노드 옆**에 놓습니다.
      * "Input" 노드의 `Success` 연결선을 "Script Filter" 노드로 연결합니다.
      * "Script Filter" 노드를 더블 클릭하여 설정 창을 엽니다.
      * \*\*이름(Name)\*\*을 `Check Temperature`로 변경.
      * **스크립트(Script)** 필드에 다음 JavaScript 코드를 입력합니다:
        ```javascript
        return msg.temperature > 25;
        ```
      * **"Add"** 클릭.
3.  **"Transformation" 노드 추가 (Create Alarm):**
      * 오른쪽 팔레트에서 **"Create Alarm"** 노드를 끌어와 **"Script Filter" 노드 옆**에 놓습니다.
      * "Script Filter" 노드의 **`True`** 연결선을 "Create Alarm" 노드로 연결합니다. (즉, 온도가 25도 초과할 때만 이 노드로 넘어옴)
      * "Create Alarm" 노드를 더블 클릭하여 설정 창을 엽니다.
      * \*\*이름(Name)\*\*을 `High Temperature Alarm`으로 변경.
      * \*\*알람 유형(Alarm Type)\*\*을 `HighTemperature`로 입력 (새로 생성).
      * \*\*심각도(Severity)\*\*를 `CRITICAL`로 설정.
      * 필요에 따라 다른 설정(예: 알람 메시지, 클리어 조건)을 추가하고 **"Add"** 클릭.
4.  **룰 체인 저장 및 활성화:**
      * 오른쪽 상단의 **"Apply Changes"** 버튼 클릭.
      * 룰 체인 목록으로 돌아와서 방금 만든 `HighTempAlert` 룰 체인의 **토글 버튼을 활성화**합니다.

\`
*A step-by-step visual guide to building the 'HighTempAlert' rule chain: showing dragging nodes, connecting them, and then a zoomed-in view of configuring the 'Script Filter' with the JavaScript code, and the 'Create Alarm' node settings. Finally, showing the activated toggle for the rule chain.*

-----

### 7단계: 대시보드(Dashboard) 생성 및 데이터 시각화

수신된 데이터를 시각적으로 확인하고, 필요하면 장치를 제어할 수 있는 대시보드를 만들어 보겠습니다.

1.  **"Dashboards"** 메뉴로 이동 (왼쪽 메뉴).
2.  오른쪽 하단의 **"+"** 버튼 클릭 후 **"Create new dashboard"** 선택.
3.  **이름(Name)** 입력 (예: `SmartHomeOverview`).
4.  **"Add"** 클릭 후 생성된 대시보드를 클릭하여 편집 모드로 들어갑니다.
5.  오른쪽 하단의 **"Edit mode"** 버튼을 활성화합니다.

**위젯 추가:**

1.  대시보드 화면 중앙의 **"+"** 버튼 클릭.
2.  **"Add new widget"** 선택.
3.  **위젯 팩(Widget Pack)** 선택 (예: `Charts`, `Analogue Gauges` 등).
4.  **위젯 유형(Widget Type)** 선택 (예: `Timeseries Line Chart` 또는 `Gauge`).
5.  **데이터 소스(Data source)** 설정:
      * **"+"** 버튼 클릭 후 **"Device"** 선택.
      * 장치(예: `LivingRoomTempSensor`) 선택.
      * **"Add"** 클릭.
      * \*\*"Key"\*\*에서 `temperature`를 선택 (또는 `humidity`).
      * 필요에 따라 **데이터 필터링, 기간 설정** 등을 조절하고 **"Add"** 클릭.
      * 위젯 설정(제목, 색상 등)을 조절하고 **"Add"** 클릭.
6.  이런 식으로 온도 게이지, 습도 라인 차트 등 필요한 위젯들을 추가합니다.
7.  모든 위젯 추가 및 배치가 끝나면, 오른쪽 하단의 **"Save"** 버튼을 클릭하여 대시보드를 저장합니다.
8.  \*\*"Edit mode"\*\*를 비활성화하여 대시보드 최종 모습을 확인합니다.

\`
*A visual walkthrough of creating a dashboard: navigating to 'Dashboards', clicking '+', naming it, entering edit mode. Then, adding a 'Timeseries Line Chart' widget, selecting the device, and picking 'temperature' as the data key. Finally, showing a complete, simple dashboard with a temperature gauge and a humidity chart.*

-----

### 8단계: 알람(Alarm) 확인

6단계에서 설정한 룰 체인(온도 25도 초과 시 알람 생성)이 제대로 작동하는지 확인합니다.

1.  왼쪽 메뉴에서 **"Alarms"** 클릭.
2.  장치에서 보내는 온도가 25도를 초과하면, 여기에 `HighTemperature` 유형의 알람이 생성되고 표시됩니다.

\`
*A screenshot or illustration of the 'Alarms' page, showing a 'HighTemperature' alarm entry with its severity and time, generated by the rule chain.*

-----

### 다음 단계

  * **사용자 정의 위젯/룰 노드 개발:** 더 복잡한 기능을 위해 직접 개발합니다. (Java, JavaScript 필요)
  * **외부 서비스 연동:** 웹훅, 이메일, SMS, MQTT 브로커 등 다양한 외부 서비스와 ThingsBoard를 연동합니다.
  * **게이트웨이(Gateway) 사용:** 여러 비표준 프로토콜 장치들을 ThingsBoard에 연결하는 게이트웨이를 설정합니다.
  * **대시보드 공유:** 다른 사용자나 공개 URL을 통해 대시보드를 공유합니다.
  * **보안 강화:** SSL/TLS 설정, 사용자별 권한 관리 등을 통해 보안을 강화합니다.

이 가이드가 ThingsBoard 사용을 시작하는 데 도움이 되기를 바랍니다\!