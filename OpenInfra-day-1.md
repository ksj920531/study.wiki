## 세션 정리
> 첫날에는 오픈스택과 관련한 세미나들이 많았습니다. <br>거의다 kubernate 기반으로 동작하는 패키지이며, 세션정리 및 ppt 파일 첨부합니다 :)

- ppt 첨부

|세션명|PPT|
|----|---|
|1. kubernate 환경에서의 volume 배포와 데이터 관리의 유연성 확보||
|2. IaaS에서 PaaS로의 고도화 여정||
|3. 오픈스택기반 온프레미스 및 멀티클라우드 연동 사례: IXcloud KDX||
|4. 넷마블의 cloud 환경에서의 보안과 네트워크 성능 보안||
|5. TACO ||
|6. Neutron LBaaS 어디까지 왔니? Octavia 소개||
|7. 컨테이너 시대에 딱 맞는 매니코어 기반의 ARM 서버|[PPT](https://www.slideshare.net/openstack_kr/openinfra-days-korea-2018-track-1-arm)|

***

## 1. kubernate 환경에서의 volume 배포와 데이터 관리의 유연성 확보
> Docker Volume은 디폴트로 로컬디스크에 저장되므로, 호스트 장애시 데이터 유실로 이루어질수 있다. persistence를 위해 외장스토리지를 사용하여 볼륨을 관리한다 (예로, NetApp docker volume plugin (Trident)). <br>
위의 내용을 kubernate 환경에서 볼륨 배포와 관리하는 방안에 대한 세미나이다.

- 정리
    - 컨테이너 도입시 데이터 관리에 따른 이슈가 제일크다.
    - 쿠버네티스 사용
      - PV(Persistent Volume): 벡엔더 스토리지로 구성 (NFS, Azure 등)하며, 스토리지 볼륨에 연결정보 포함
      - PVC(Persistent Volume Claim): 데이터 저장장치를 요청하기위해 사용자가 생성하며, 사용자 선택을 위한 access mode 등 표기됨 
      - Trident plug-in 설명
        - NetApp docker volume plugin
        - dynamic provisioning 지원 (어드민의 개입없이 사용자가 volume 배포)
        - 빠른 데이터 복제 가능
        - ro/rw access mode 지원
        - PV를 생성할 필요가 없음
        - StorageClass (IOPS limit 제한할수있다)
      - 그럼 static provisioning 이란?
        - PV를 생성(ex. NFS에 볼륨만든다) -> PVC(사용자)가 rw/ro 모드로 볼륨이 필요해 -> PV 컨트롤러가 수행
    - Trident plug-in을 이용한 NFS 가용성 테스트
      - pod가 죽을경우 새롭게 Trident 기동하면서, 이전의 storage를 물고 생성된다.
      - h/w 장애 유발시 어떻게 데이터를 들고가는지 확인
      - kuber의 Trident를 통해서 storage class를 정의하게 된다. (직접 storage class를 정의하는것이 아니다)
      - pod가 생기는 동시에 PV, PVC 생성됨을 확인 가능 (policy: bound 의미는 컨테이너에서 연결이 가능하다라는 뜻)
    - H/W 장애 유발
        - 노드 셧다운
            - 자동으로 다른노드에 생성되는것을 확인 (서비스 문제 없음)
        - 네트워크 다운
            - 네트워크 단절이 되면 nfs hang 현상이 발생 (실제 다 hang이 걸리게 됨)
            - 네트워크 문제가 생겼던 pod만 문제가 생겼지만, 다른 노드에서는 정상적으로 되는것을 확인
            - defaul-option=hard_mount로 되어있는데, hang과 cpu 과부하가 발생하면 생김 (운영적인 면에서는 굳이 hard-mount를 사용해야할까?)
        - 스토리지 다운
            - 컨트롤러를 이중화 (second로 넘어가는것을 확인)




## 2. IaaS에서 PaaS로의 고도화 여정
> 인프라 확장과 관리는 좋아졌지만, 여전히 개발자 관점에서는 "개발, 테스트, 운영환경 간 호환성 문제" 등의 불편함들이 있다. 컨테이너 환경으로 가기위해서는 docker, kubernates 등 사전지식이 필요하고, PaaS를 위해 모니터링, 관리, 형상관리 및 배포도구를 도와주는 "아코디언" 프로젝트를 설명하는 세미나이다.

- 정리
    - 인프라 관점은 줄어들었지만, 소프트웨어 라이센스 비용은 줄어들었을까?
    - 소프트웨어 개발 비용은 절감되었는가?
      - 노드에 설치하고 세팅하는 작업이 필요함 (노드별 설정값 다름)
      - 설치 사례중, 물리노드가 아닌 vm위에 설치해달라 요구사항도 있음
      - 개발, 테스트, 운영 환경 간 호환성 문제가 계속 발생됨
      - 기능요구가 많아지기때문에 배포 힛수가 더많아지고 증가한다.
    - container 관리 자동화 도구
        - mesos, kubernates, docker swarm
    - paaS로 가려면 어떤것이 추가적으로 더필요하나? (docker + kubernate를 가지고 있다면?)
        - 모니터링(성능모니터링, 로그분석), 관리(프로젝트 외 컨테이너 저장소 등), 개발과 관련된 형상관리 배포도구
    - 아코디언 프로젝트
        - 서비스 중단없이 배포 & 확장 + 미들웨어 및 인프라 관리(kuber, docker)
        - private과 public 클라우드도 지원한다.


## 3. 오픈스택기반 온프레미스 및 멀티클라우드 연동 사례: IXcloud KDX
> on-premise 기업들은 인프라환경 관리의 어려움, 자원추가에 따른 신속한 대응 어려움, cloud 환경 전환에 따른 어려움을 겪고 있다. 오픈스택 기반의 IX cloud에서는 기존의 on-premise를 유지하거나 축소하여, 일부를 cloud로 전환하는 작업을 설명한다.

- 정리
    - iX cloud란?
      - openstack 기반의 public cloud 서비스 제공
      - sotrage, nwetwork, orchestration, backup, monitoring, firewall, multi-cloud(AWS, azure) 연동
    - AWS와 아마존과 연결가능한 cloud storage를 제공한다.
    - 왜 멀티클라우드가 필요할까?
        - DDos 공격위험 감소 (다른 클라우드 환경에서 서비스 유지 가능)
        - 시스템의 신뢰도 및 장애 발생 해소
        - 서비스의 다양화 (벤더사 만의 특장점인 네트워크속도, 지역적 이슈 등)을 파악하여 최적화된 인프라 구성 가능
    - Hybrid cloud (public 통신에서 private 통신으로의 전환)
        - 현재 서비스 범위는 aws, ms, kdx로 제한한다.
        - private 망을 통하지 않기때문에 높은 퍼포먼스를 획득한다.
    - 네트워크 확장에 대한 구현방식 고려
        - openstack이 아닌 site 영역(on-premise, AWS)이 있고, internal site(=openstack 기반) site 영역
        - Layer-3 isolation 고려대상 (VRF)
            - 각각의 독립된것과 hub는 vlan으로 구성 (?)
        - 사용자와 네트워크 수에 따라서 관리포인트가 늘어나며,
        - 내년쯤 상용예정 (IDC를 각 지역에...)
    - DVR + KDX 사례
      - 고객이 신청하면 인프라 차원에서 private 통신을 연결하게 되며, 어떻게 KDX 연결되는지에 대한 얘기
        - 1. 오픈스택의 가상 라우터인 qrouter routing 설정 
        - 2. vrf 설정 -> fhrp에 의한 ha 설정 -> vlan 인터페이스 할당
        - 3. 서로간의 routing table을 교환하고, on-premise의 네트워크 서브net까지 통신가능하게 됨



## 4. 넷마블의 cloud 환경에서의 보안과 네트워크 성능 보안
> 클라우드 성능을 올리기 위한 방법과, 보안을 위한 방화벽은 어떻게 구성하였는지 설명한다.

- 정리
    - 클라우드의 성능을 어떻게 끌어올렸는지? 보안은?
    - 초기에 Linux Bridge + open vSwitch로 사용 (하지만, 게임은 고성능 패킷처리때문에 DPDK-OVS 사용)
      - native-obs: 모든코어가 네트워크에 참여 (어플리케이션도 참여)
        - 최종적으로 VM에 도달
      - dpdk-ovs: 특정 코어만을 할당하여 네트워크 사용함
        - PMD를 통해 user-space로 바로 도달 (kernel space에 도달안함)
        - context swiching에 도달하지 않기떄문에 성능 향상
        - VM에 코어를 할당하는수가 줄어들긴한다.
      - linux-bridge, dpdk-bridge
    - 방화벽 구성
        - iptable 이용한 방화벽 구성
          - user space 만을 사용하여 트래픽 제어 불가능
        - switch에 방화벽 구성
          - host 내부에서 흐르는 트래픽은 제어를 할수없음
        - openflow를 활용한 구성
          - l2모드에서도 트래픽 제어 가능
          - host 내부에서 흐르는 트래픽 제어 가능
    - 병목의 원인은?
        - EMC라는 내부에 캐시가 있는데
          - NIC으로 들어온 패킷 -> EMC 내부에 해당 hash값이 있는 패킷정보 확인 -> 체크가 되지 못했을경우 -> datapath classifier -> 못할경우 -> ofproto classifier 최종적으로 결정
          - 대략의 cache miss 발생
         - 성능테스트 환경설정 변경
          - EMC Size (8192 -> 16384): DDOS가 아닌이상 들어오기 힘든 트래픽
          - cache entry가 560MB 정도 잡았기에, 2배 늘린다고 해서 메모리에 큰 위협을 주지는 않는다
     - Q&A
         - dpdk ovs는 안정성 이슈가 많다.



## 5. TACO
> "TACO"는 기존의 오픈스택이 가진 복잡성을 해결하기 위해 만든 프로젝트이다. 설정이나 소프트웨어 변경에 대한 자동테스트(기능, HA 안전성)를 통해 안정적인 오픈스택을 제공한다.
  
- 정리
  - TACO란?
    - Openstack + Kubernates(컨테이너 오케스트레이션) + Docker(컨테이너 기술) + Helm(자동화 기술)
  - 오픈스택 사용에 있어서 구축과정과 문제점들이 존재 (네트워크 configuration 어떻게 구성할지 등의 고민)
  - openstack 구조를 보면, 서비스간에는 API로 통신하고, 서비스내 컴포넌트들은 MQ로 구성되어있음
  - CI
    - Cookiemonster 사용하면 컨테이너 내에서 장애환경을 만들수있는 시물레이션 툴을 사용
      - SKT에서 개발한 오픈소스 (https://github.com/sktelecom-oslab/cookiemonster)
    - 동시에 Rally 테스트 실행 (서비스의 정상작동 확인)
  - CD
    - Ariship의 armada를 사용
    - 오케스트레이션 해주는 배포 툴

## 6. Neutron LBaaS 어디까지 왔니? Octavia 소개
> 오픈스택의 로드밸런스 솔루션을 위한 octavia 소개이다.

- 정리
  - LBaaS
     - 디바이스 드라이버는 기본 HAProxy
     - v1
       - http, tcp 로드밸런싱 지원
       - 상용 벤더와의 연동을 위한 드라이버 지원
     - v2
       - L7 컨텐츠 스위칭, 리스터 추가, pool sharing (기존에는 virtual ip당 pool이 하나 존재함)
       - 리스너를 통해 하나의 LB에 다수의 포트 생성가능
       - TLS 연결 지원
     - Neutron이 커져서 분리하게되어, LBaaS가 없어짐
  - Octavia
     - 사용자가 직접 scale out이 가능함
     - LBaaS 프로젝트에서 파생
     - x-forward-for=enable하면 cli_ip를 확인할수 있음
     - VM 하나당 proxy가 생김 (scale out 유연)


## 7. 컨테이너 시대에 딱 맞는 매니코어 기반의 ARM 서버
> 컨테이너 기반의 클라우드로 소프트웨어 원가절감이 되었다면, 이제는 하드웨어 원가절감을 위해서 저전력 ARM 서버를 만든 세미나이다. 

<details>
   <summary>내용 펼쳐보기</summary>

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