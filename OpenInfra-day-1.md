> 첫날에는 오픈스택과 관련한 세미나들이 많았습니다. <br>모두 kubernate 기반으로 동작하는 패키지이며, 세션정리 및 ppt 파일 첨부합니다.

- 스케줄표 참고: https://www.openinfradays.kr/#schedule
<br>

***

### 1. kubernate 환경에서의 volume 배포와 데이터 관리의 유연성 확보
> Docker Volume은 디폴트로 로컬디스크에 저장되므로 호스트 장애시 데이터 유실로 이루어질수 있다. 그래서 persistence를 위해 외장스토리지(NetApp docker volume plugin. Trident)를 사용하여, kubernate 환경에서 배포 및 관리하는 세미나이다.<br>

<details>
   <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-1-kubernetes-volume
- why?
  - docker volume은 로컬디스크에 저장되므로, 호스트 장애시 데이터 유실로 이루어진다.
  - 외장스토리지를 사용하여 persistence를 지원해야한다.
- kubernate를 사용한 볼륨관리
  - **PV(Persistent Volume):** 벡엔더 스토리지로 구성 (NFS, Azure 등)과 볼륨 연결정보 포함
  - **PVC(Persistent Volume Claim):** 데이터 저장장치를 요청하기위해 사용자가 생성하며, 사용자 선택을 위한 access mode 표기 
- Trident plug-in 설명
  - NetApp docker volume plugin
  - dynamic provisioning 지원 (어드민의 개입없이 사용자가 volume 배포)
  - 빠른 데이터 복제 가능
  - ro/rw access mode 지원
  - PV를 생성할 필요가 없음
  - StorageClass (IOPS limit 제한가능) 
- 반대로 static provisioning 이란?
  - (1) PV 생성(=NFS에 볼륨을 생성한다)
  - (2) PVC(사용자)가 rw/ro 모드로 볼륨이 필요해라고 PV에게 요청한다
  - (3) PV 컨트롤러가 수행한다
- Trident plug-in을 이용한 테스트
  - NFS 가용성 테스트
    - pod가 죽었을때, 새롭게 Trident 기동한후 이전의 storage로 생성된다.
    - pod가 생기는 동시에 PV, PVC 생성됨 확인 
  - H/W 장애 유발
    - 노드 셧다운
      - 자동으로 다른노드에 생성되는것 확인
    - 네트워크 다운
       - 네트워크 단절이 되면 nfs hang 현상이 발생 (실제 다 hang이 걸리게 됨)
       - 네트워크 문제가 생겼던 pod만 에러발생되며, 다른 노드에서는 정상동작 확인
       - defaul-option=hard_mount로 되어있으며, hang과 cpu 과부하가 발생하면 생김
    - 스토리지 다운
      - 컨트롤러를 이중화하였으며, second로 넘어가는것 확인
</details>

<br><br>

### 2. IaaS에서 PaaS로의 고도화 여정
> 인프라 확장과 관리는 좋아졌지만, 개발자 관점에서는 "개발, 테스트, 운영환경 간 호환성 문제" 등의 불편함은 존재한다. 그이유는 컨테이너 환경으로 가기위해서는 docker, kubernates 등 사전지식이 필요하고, PaaS를 위해 모니터링, 관리, 형상관리 및 배포도구가 필요하기 때문이다. <br>
이를 전체적으로 도와주는 "아코디언" 프로젝트를 설명한다.


<details>
    <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-1-iaas-paas
- why?
  - 인프라 확장과 관리는 좋아졌지만, 소프트웨어 개발 비용은 절감되었을까?
    - 노드에 설치하고 세팅하는 작업 필요함 (노드별 설정값 다름)
    - [설치사례1] 물리노드가 아닌 vm위에 설치해달라는 요구사항으로 인해 삽질많이함
    - 개발, 테스트, 운영 환경 간 호환성 문제 발생
    - 기능요구가 많아지므로 배포 힛수 증가
  - 사전지식 필요
    - container 관리및 자동화 도구
      - mesos, kubernates, docker swarm
    - paaS로 가려면 추가적으로 필요한 사항
      - 모니터링 (성능모니터링, 로그분석)
      - 관리 (프로젝트 외 컨테이너 저장소 등)
      - 개발과 관련된 형상관리 배포도구
- 아코디언 프로젝트
  - 위의 불편함을 아코디언 프로젝트를 생성
  - 서비스 중단없이 "배포, 확장, 미들웨어 및 인프라 관리" 지원
  - private & public 클라우드 지원

</details>
<br><br>


### 3. 오픈스택기반 온프레미스 및 멀티클라우드 연동 사례: IXcloud KDX
> on-premise 기업들은 "인프라 관리, 자원추가에 따른 신속한 대응, cloud 환경 전환"에 대해 어려움을 겪고 있다. 이로인해 오픈스택 기반으로 한 IX cloud에서는 기존의 on-premise를 유지하거나 축소하여, 일부를 cloud로 전환하는 작업을 설명한다.

<details>
    <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-2-ixcloud-kdx
- why?
  - on-premise 기업들은 "인프라 관리, 자원추가에 따른 신속한 대응, cloud 환경 전환"에 대해 어려움을 겪고 있다.
- iX cloud란?
  - 기존의 on-premise를 유지하거나 또는 축소하여, 일부를 cloud로 전환하는 솔루션
  - openstack 기반의 public cloud 서비스 제공
  - storage, network, orchestration, backup, monitoring, firewall, multi-cloud(AWS, azure) 연동
  - AWS, 아마존과 연결가능한 cloud storage 제공
- 왜 멀티클라우드가 필요할까?
  - DDos 공격위험 감소 (다른 클라우드 환경에서 서비스 유지 가능)
  - 시스템의 신뢰도 및 장애 발생 해소
  - 서비스의 다양화 (벤더사 만의 특장점인 네트워크속도, 지역적 이슈 등)을 파악하여 최적화된 인프라 구성 가능
- iX cloud 기능 설명
  - Hybrid cloud
    - public 통신에서 private 통신으로의 전환
    - private 망을 통하지 않기때문에 높은 퍼포먼스를 획득
    - 현재 서비스 범위는 aws, ms, kdx로 제한
  - 네트워크 확장에 대한 구현방식 고려
    - site연결은 external 영역(on-premise, AWS), internal 영역(openstack 기반) 으로 나눌수 있음
    - 네트워크 가상화 관점에서 Layer-3 구성이 제일 관건
      - isolation 고려대상 (Virtual Routing and Forwarding)
      - 사용자와 네트워크 수에 따라서 관리포인트가 늘어나며, 내년쯤 사용화 예정

</details>
<br><br>

### 4. 넷마블의 cloud 환경에서의 보안과 네트워크 성능 보안
> 클라우드 성능을 올리기 위한 방법, 보안을 위해 어떻게 방화벽을 구성하였는지에 대한 세미나이다.

<details>
    <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-2-cloud-xfw-dpdk-ovs
- 클라우드 성능 향상
  - 초기에는 "Linux Bridge + open vSwitch"로 사용했지만, 게임은 고성능 패킷처리로 인해 DPDK-OVS 사용
  - 용어 설명
    - **DPDK-OVS:** 특정 코어만을 할당하여 네트워크 사용함
      - PMD를 통해 user-space로 바로 도달 (kernel space에 도달안함)
      - context swiching에 도달하지 않기떄문에 성능 향상
      - VM에 코어를 할당하는수 줄어듬
        - linux-bridge, dpdk-bridge
    - **Native-OVS:** 모든 코어가 네트워크에 참여
      - 최종적으로 VM에 도달
- 방화벽 구성
  - 아래의 3가지 방법으로 모두 테스트 수행
  - iptable 이용한 방화벽 구성
    - user space 만을 사용하여 트래픽 제어 불가능
  - switch에 방화벽 구성
    - host 내부에서 흐르는 트래픽은 제어 불가능
  - openflow를 활용한 구성
    - l2모드에서 트래픽 제어 가능
    - host 내부에서 흐르는 트래픽 제어 가능
- 병목의 원인은?
  - EMC라는 내부 캐시로 인해 원인발생
    - (1) NIC으로 들어온 패킷
    - (2) EMC 내부에 패킷에 대한 hash값이 있는지 확인
    - (3) 없을경우 datapath classifier 확인
    - (4) 없을경우 ofproto classifier에서 최종 결정
    - 결론은 대량의 cache miss 발생
  - 성능테스트로 인해 환경설정값 변경
    - EMC Size를 "8192 -> 16384"로 변경
      - 디도스가 아닌이상 들어오기 힘든 트래픽이기 때문이다.
    - cache entry가 560MB 정도 잡았기에, 2배 늘린다고 해서 메모리에 큰 위혐 주지않음

</details>
<br><br>

### 5. TACO
> "TACO"는 기존의 오픈스택이 가진 복잡성을 해결하기 위해 만든 프로젝트이다. <br>
TACO는 설정이나 소프트웨어 변경에 대한 자동테스트(기능, HA 안전성)를 지원하며 안정적인 오픈스택을 제공한다.
  
<details>
   <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-1-taco-skt-all-container-openstack-cloud-native
- why?
  - 오픈스택 사용에 있어서 구축과정과 문제점들이 존재한다. 
    - 네트워크 설정값을 어떻게 구성할지 등에 대한 고민
- TACO 설명
  - Openstack + Kubernates + Docker + Helm(자동화 기술)로 구성된다.
  - openstack 구조를 살펴보면, 서비스간에는 API로 통신 + 서비스내 컴포넌트들은 MQ로 구성
  - CI
    - 컨테이너 내에서 장애환경을 만들수있는 Cookie monster툴 사용
      - SKT에서 개발한 오픈소스 (https://github.com/sktelecom-oslab/cookiemonster)
    - 동시에 서비스의 정상작동여부 확인
  - CD
    - 배포툴은 Ariship의 armada 사용
</details>
<br><br>

### 6. Neutron LBaaS 어디까지 왔니? Octavia 소개
> 오픈스택에서 로드밸런스 솔루션을 위한 octavia 설명이다.

<details>
   <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-2-neutron-lbaas-octavia
- LBaaS 설명
  - Octavia 프로젝트는 LBaaS에서 파생되었다.
    - 디바이스 드라이버는 HAProxy
  - v1
    - http, tcp 로드밸런싱 지원
    - 상용 벤더 연동을 위한 드라이버 지원
  - v2
    - L7 스위칭, listener 추가, pool sharing (기존에는 virtual ip당 pool이 하나 존재함) 지원
    - listener를 통해 하나의 LB에 다수의 포트 생성가능
- Octavia
  - 사용자가 직접 scale out 가능
  - LBaaS 프로젝트에서 파생
  - x-forward-for=enable하면 client_ip를 확인 가능
  - VM 하나당 proxy 생성

</details>
<br><br>

### 7. 컨테이너 시대에 딱 맞는 매니코어 기반의 ARM 서버
> 컨테이너 기반의 클라우드로 소프트웨어 원가절감이 되었다면, 이제는 하드웨어 원가절감을 위해서 저전력 ARM 서버를 만든 세미나이다. 

<details>
   <summary>내용 펼쳐보기</summary>
<br>

- **발표자료:** https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-1-arm
- why?
  - 현재 데이터센터에 냉각비를 위한 전기세 비용이 매우 비싸다.
  - 클라우드로 소프트웨어 원가절감이 되었다면, 이제는 하드웨어 원가절감이 필요하다.
- 정리
  - 서버의 성장 필요
    - 가상화를 위한 하이퍼바이저는 높은 컴퓨터 성능이 필요하고, 컨테이너는 CPU 코어수가 많이 필요하다.
    - 서버시장은 인텔이 독점하였으며, 거의 "코어개수 증가 + FPG와 같은 변종 CPU를 생산" 기술력이 대부분이다.
  - ARM 서버 장점
    - **비효율적인 서버 랙 공간:** 인텔대비 50% 이하의 낮은전력을 사용하고 있기때문에, 랙당 2배이상의 서버사용 가능
  - ARM 서버 마더보드 설계
    - 스마트폰은 별도의 전원관리 칩이 제공되지만, 서버전용 전원을 위한 5단계의 Power on sequence 설계
    - 서버를 구성하는 기술 요소
      - H/W
        - PCB, Chassis, BMC H/W (원격으로 관리)
      - S/W
        - BIOS, OS, 디바이스 드라이버, 가상화, BMC
  - Q&A
    - www.packet.net에 들어가면 실제 ARM칩을 사용해서 클라우드를 상용하고 있다.
    - 요즘 ARM칩에 AI로직도 추가하고 있다.

</details>