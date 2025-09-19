

실제로 많은 사용자들이 라즈베리 파이를 이용해 ThingsBoard를 구동하여 개인적인 IoT 프로젝트나 소규모 PoC(개념 증명)를 진행합니다.

### 라즈베리 파이에 ThingsBoard 설치하는 방법

주로 두 가지 방법이 사용됩니다:

1.  **ThingsBoard 공식 스크립트를 이용한 직접 설치 (DEB 패키지):**
    * ThingsBoard는 데비안(Debian) 기반 시스템(라즈베리 파이 OS도 데비안 기반)을 위한 설치 스크립트를 제공합니다. 이 스크립트를 실행하면 필요한 모든 종속성(PostgreSQL, Java 등)을 자동으로 설치하고 ThingsBoard를 설정해 줍니다.
    * **장점:** 비교적 간단하고, ThingsBoard 공식 가이드를 따르기 때문에 안정적입니다.
    * **단점:** 라즈베리 파이의 리소스(특히 메모리)를 많이 사용하게 되어 다른 작업을 동시에 수행하기 어려울 수 있습니다. 설치 과정에서 Java 버전 충돌 등의 문제가 발생할 수도 있습니다.

2.  **Docker를 이용한 설치:**
    * 라즈베리 파이에 Docker를 설치한 후, ThingsBoard Docker 이미지를 사용하여 컨테이너로 실행하는 방법입니다.
    * **장점:**
        * **환경 격리:** ThingsBoard와 관련된 모든 종속성이 컨테이너 내부에 격리되어, 라즈베리 파이의 기존 시스템에 영향을 주지 않습니다.
        * **간편한 배포/관리:** `docker-compose` 파일을 사용하여 쉽게 설치하고 시작/중지할 수 있습니다.
        * **유연성:** 다양한 버전의 ThingsBoard를 쉽게 테스트하거나 전환할 수 있습니다.
        * **자원 관리:** Docker의 자원 제한 기능을 사용하여 ThingsBoard가 너무 많은 리소스를 사용하지 않도록 제어할 수 있습니다.
    * **단점:** Docker에 대한 기본적인 이해가 필요합니다.

\`
*A visual representation of the two installation methods: on the left, a Raspberry Pi icon with an arrow pointing to a 'ThingsBoard Direct Install' box, and then to a ThingsBoard logo. On the right, a Raspberry Pi icon -> 'Docker Daemon' icon -> 'ThingsBoard Docker Container' icon -> ThingsBoard logo. Clearly distinguish the paths.*

### 라즈베리 파이 설치 시 고려사항

* **성능 제한:** 라즈베리 파이는 PC나 서버에 비해 성능이 제한적입니다.
    * **메모리(RAM):** ThingsBoard(특히 Java 기반)는 상당한 메모리를 사용합니다. **최소 4GB RAM을 가진 라즈베리 파이 4 모델**을 권장합니다. 2GB 모델에서는 구동이 매우 어려울 수 있습니다.
    * **CPU:** 복잡한 룰 체인, 대규모 데이터 처리, 여러 장치에서 동시에 많은 데이터를 보낼 경우 CPU 사용량이 높아져 응답 속도가 느려질 수 있습니다.
* **저장 공간:** 운영체제와 ThingsBoard, 그리고 수집된 데이터(PostgreSQL)를 저장할 충분한 공간이 필요합니다. **최소 32GB 이상의 고품질 Micro SD 카드** 또는 **SSD (USB to SATA 어댑터를 통해 연결)** 사용을 권장합니다. Micro SD 카드는 수명이 짧을 수 있으므로 SSD가 더 안정적입니다.
* **지속적인 구동:** 라즈베리 파이가 24시간 안정적으로 구동되어야 ThingsBoard가 데이터를 끊김 없이 수집하고 처리할 수 있습니다.
* **네트워크:** 안정적인 유선 네트워크 연결을 권장합니다.

### 결론

라즈베리 파이에 ThingsBoard를 설치하는 것은 가능하며, 소규모 개인 프로젝트에는 충분히 활용할 수 있습니다. 특히 **라즈베리 파이 4 (4GB 이상 모델)에 Docker를 이용하여 설치하는 것을 가장 권장**합니다. 이렇게 하면 시스템 자원 관리도 용이하고, 나중에 문제가 생겼을 때 트러블슈팅도 비교적 쉽습니다.

하지만 상용 서비스나 대규모 IoT 프로젝트에는 라즈베리 파이의 성능 한계 때문에 적합하지 않을 수 있으며, 전용 서버나 클라우드 기반 서비스(ThingsBoard Cloud)를 고려해야 합니다.