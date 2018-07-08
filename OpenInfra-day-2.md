## 세션 정리
> 둘째날에는 kubernate 관련 세미나들이 많았습니다. <br>거의다 kubernate 기반으로 동작하는 패키지이며, 세션정리 및 ppt 파일 첨부합니다 :)

- ppt 첨부

|세션명|PPT|
|----|---|
|1. Mesos to Kubernetes, cloud native 서비스를 위한 여정||
|2. Kubicorn - Building Simple Kubernetes Infrastructure||
|3. KuberMonkey를 통한 Chaos 엔지니어링 실전 운영하기||
|4. 딥다이브: immutable Kubernetes architecture||

***

## 1. Mesos to Kubernetes, cloud native 서비스를 위한 여정
> 설명필요

- 정리
    * mesos vs kubernetes
        * 주도권이 mesosphere로 넘어가면서 신규버전 서비스를 위해서 DC/OS로 신규 구성 필요
        * 쿠베네티스에 동작하면 마이그레이션도 편하다는 장점
        * 운영 편의성과 오픈소스 생태계가 큰 장점
        * kubernates 장점
            * local proxy 기능을 이용한 디버깅
                * 서비스 참여중이던 pod 격리가능
                * pod(컨테이너)의 로그를 볼수있다 (시나리오는 웹으로 access한 로그)
                * pod가 떠있는 ip, port 없이도 웹으로 접속가능 (local로 port-forwarding 통해서)
                * 장애복구시 등급이 높은애들부터 살리기에 유용 (서로 먼저 살아나려고 하지않음)
            * cloud native pattern
                * ms 아키텍처에는 유레카라는 애가 
                * 쿠버네이트가 서비스와 replica 정보를 가질수있으니, 유레카라는 애가 없어도 가능. (오케스트레이션에 넘기는것도 가능)
                * pod 컨테이너끼리 볼륨 share 가능
                * 컨테이너 설계
                    * HOP
                        * 오케스트레이트가 pod 상태를 볼수있는게 필요
                        * 컨테이너는 살아있는데, 트래픽이 받을 준비가 아직 안됬다는 API 제공 (헬스체크)
                        * 컨테이너 안에서 파일로 로그를 쌓으면?
                            * 호스트와 disk 공유를 하기떄문에 리밋이 없으면 호스트 장애가 일어난다
                            * -> stderr,, stdout으로 보내면 오케스트레이터가 자동으로 log 쌓는게 가능 (잘 모르겠는...)
                        * LCP (Life-cycle conformance principle)
                            * SIGTERM / SIGKILL 처리 필요
                            * TERM 처리가 없으면 Task를 유실하고 그냥 종료 (graceful이 안됨)
                            * 쿠버네티스 경우 Prestop / PostStart 으로 활용 가능
                        * 컨테이너 오케스트레이션만으로는 부족하다.
                        * 어플리케이션의 cloud Native로의 변화 필요
            * Resource별 event tracking
                * marathon의 경우 image pull이나 리소스가 없어서 스케줄링에 실패했을떄 waiting 상태로 기다리고 있음
            * native 기반으로 젠킨스, 카프카 등등을 지원하게 됨
    * tag 릴리즈가 되면 git webhook 사용해서 자동빌드를 함

## 2. Kubicorn - Building Simple Kubernetes Infrastructure
> 설명

- 정리
    * 쿠버네티스 구조
    * kuberspray
        * 아무것도 모르는 상태에서 쿠버네티스 설치 적절 (ansible로 구성)
        * 노드에 root 권한 필요
        * ansible이기 때문에 모든 노드에 python 필요
        * 몇개의 thread로 돌릴지 설정가능 (설치까지는 약 7분정도 걸림)
    * k8s-cluster.yml
        * kube_service_addresses: 물리 ip가 아닌 virtual ip를 넣어야 한다.
        * kube_pods_subnet:
    * User group
      * DB접속시 ip, port 어떻게 관리? DNS 기반으로 연결하려면?
      * 사용량이 급증했을떈?
      * 어플레킹션을 멀티 인스턴스로 띄우고 로드밸런서로 연결하는 방법은?
      * master 3대, 노드 4댕
      * RSVP DM 배포 yaml
        * DB를 찾아가기위해 label 값으로 설정
        * service-port
        * target-port: db port
        * affinity의 podAntiAffinity의 requiredDuringScehdulingignoredDuring… 옵션이 있음
            * 해당 노드에 db가 running중이면 피해라.
    * 배포가 완료되면
        * 서비스 ip (클러스터 ip) - 물리노드 ip가 아님
        * 컨테이너 ip
    * 도커이미지에 python3:-alpine (가벼운거 넣음)
    * Ingress Controller로 요청 -> ingress 통해서 -> 서비스 -> 하나는 01-web 또다른 하나는 04-web (ngix나 reverse-proxy로 되어있음)
    * 실습
        * github.com/seungkyua/rsvpapp.gi
        * rsvp-web을 띄워도 node-ip:node-port로 접속 (ssl 설정 불가능)
        * ingress가 떠있는 컨트롤이 있으면, 도메인을 가지고 들어올수있음 (ssl 설정 가능)
            * pod 2개가 있으면 로드벨런스가 자동으로 접속해준다.
        * kubernates korea user group (www.facebook.com/groups/k8skr/
    * Q&A
        * ingress 컨트롤은 멀티 pod의 namespace를 다 볼수있다 (제한할수도 있고)
    * kops를 활용한 클러스터 운영 및 CI/CD 배포 방법
      * 필요한 인스턴스
        * master, node, 오토 스케일링이 필요하니깐 EBS(?)
      * 이런거 다모르겠으면? kops를 사용해라
      * 아마존에서 EKS라는것으로 마스터노드를 관리해주므로, 우리는 노드장비만 신경써라 (시간당 0.2달러, 120시간 돌렸을시 32달러)
      * 젠킨스 X
        * 쿠버네티스를 위한 빌드 배포 플랫폼
        * gitOps를 사용해서 stage, production 환경에 배포 해줌
          * 젠킨스 명령을 통해서 stage 완료되면 staging에 배포해주는 커맨드 지원
      * heapster: cpu 및 메모리 정보 모니터링


## 3. KuberMonkey를 통한 Chaos 엔지니어링 실전 운영하기
> 설명

- 정리
    * 실서비스에 장애를 주입하여, 출시전 테스트에서 드러나지 않은 아키텍처 상의 문제를 드러내는것
    * 사례. github와 비슷한 gitlab에서 장애가 발생했는데, 트위터에 올려서 장애복구하는것을 보여줄게 라는 신뢰성을 보여줌
    * [모든 회사에서 장애 사례들] github.com/danluu/post-morterms
    * 장애가 났을땐 어떻게 해야되나?
        * [1] 장애가 나더라도 신속한 복원 (아마존)
            * 회사내의 자원을 일부러 없애는 테스트
        * [2] Netflix
            * 초기 자본이 없어서 AWS으로 시작했는데, 클라우드에서 실패를 많이 겪음
            * 넷플릭스 내부에 Goriila, Kong을 사용
            * 현재는 데이터센터 없이 동작중
        * 하나의 region이 죽으면 2~3개의 IDC가 죽는다는걸 의미 (그럼 다른 region에서 돌아가야 한다)
        * 개발자가 주로 테스트는 트래픽, 로드 부하를 주는 작업
        * 여기서 Chaos Tool에서는 로드밸런서 뒤에 있는 서버를 죽이는 방법
        * Choas 종류
            * Chaos Gorilla
                * Zone Fail
            * Chaos Kong
                * Region Fail
    * 전제조건
        * Cloud에서 유동성있게 가능 (실제 물리서버는 개발자가 끄고 켤수는 없자나)
        * DevOps 필요 (인프라 환경 자동화)
        * Micro Service가 있다면 적절한 환경
    * 참고 링크
        * http://principlesofchaos.org
        * 전자책이 있으니 참고 (#포토)
            * 바로 도입하는것이 아니라 책의 9-chapter에 보면 단계별로 도입하라는 내용이 있음
    * Demo
        * 카오스몽키 (인스턴스 레벨에서 서버를 죽이는)
            * JAVA로 만들어져있고, 컨테이너들이 있는 클러스터에 배포한다.
            * 모니터링이나 그런건 지원안함
            * Spinnaker에 카우스몽키 툴을 넣었음
        * KubeMonkey (쿠버네티스를 위한 Chaos)
            * 간단하게 pot만 죽이는 경우
            * pod을 죽였는데, 서비스는 잘돌아간다 (?) 내가 잘못들은거같음….. <—————————————
    * www.facebook.com/groups/chaosengkorea

## 4. 딥다이브: immutable Kubernetes architecture
> 설명

- 정리
    * linuxkit이 작년에 발표된 이후로 kubernetes 아키텍처 고민
    * 회사 자원을 사용하기때문에 public cloud(AKS, EKS, GKE)는 사용하고 있지 않음
    * 관리 tool
        * (자유도) public cloud > kubicorn, kops > kubespray > kubeadm
        * public cloud
            * AKS, EKS, GKE
            * kubicorn, kops
            * kubespray
            * kubeadm
        * private cloud
            * kubeadm (범용성이 조금더 높음)
            * kubespray
    * by code
        * 개발자들이 공감하는것: 시스템 및 응용프로그램을 여러번 업그레이드 한 서버
        * 서버를 손으로 관리하다보니, 각각의 서버마다 조금씩 다르게 됨 (문제가 재현이 되지 않음)
            * stage에서 재현할수없다면, production에서 해결하기 힘들어지는 문제
        * 절차적 구조기반일수록, 실패시 특정이벤트가 무시될수 있음
        * 오래된 서버와 새로운 서버에 적용된 패치가 다름
            * [ex] 오래된 서버에는 patch 1~2까지 적용
            * [ex] 새로운 서버에는 패치1+2+3+4까지 적용
            * 오래된 서버를 주기적으로 제거하면, 테스트해야할 경우의수는 줄어들지 않을까?
    * by image
        * packer
        * mutable vs immutable
            * mutable 구조는, 업데이트 하기위해 사전에 어떤방법으로 해야하는지 알고있어야 함
            * immutable한 방식은 삭제 -> 생성
            * immutable: code와 data를 분리하기 위한것이다
        * unikernel
            * guestOS를 빼고 위에 컨테이너를 올린다고 생각하면된다
            * 어디서 사용하고있나?
                * 맥안에서 hyperkit이라는게 돌아가고있음
                * vpn kit도 사용하고있다.
            * 컨테이너 장점들을 많이 가져가서 학술적으론 관심을받았지만, 실제로 쓰기엔 사용성이 부족하다
            * 2017년에 linuxkit이 나오면서,
        * linuxkit
            * code와 data가 확실하게 분리됨
            * persistent storage를 위해서는 data는 추가적인 스토리지
            * 주요커맨드: build, push, run
            * on-boot (부팅후 일련의 작업들)
            * linuxkit kubernetes onboot
                * cloud init에서 조금무거워서 golang으로 쪼개서 metadata, mounts 등으로 쪼갬
            * container os와 차이점은?
                * core commiter가 linux-kit으로 변경하려고 한다.
    * 데모
        * 패키지들을 여기저기서 땡겨와서 rootfs로 함축한다고 보면된다.
        * 맥에서는 docker run 옵션에서 ssh key를 주고, ssh를 통해 ctr 커맨드를 사용하고
            * 그러니깐 결론적으로 pod 안의 컨테이너에 접속해서 kubectl을 사용한다는 얘기인거같음
        * k8s infra는 immutable(code)
        * k8s에 올라가는 app은 mutable (data) —> 네트워크처럼 static하게 가져갈 정보가 아닌거지
    * linux kit + k8s
        * 노드 bootup시 해야할일
            * master (kubeadm init) + node (kubadm join)
        * node 삭제
            * drain
            * VM을 삭제한후 kubectl을 통해 노드 삭제한다.
        * graceful 종료를 체크해야한다.
            * tini라는 툴을 써서 다 종료하는 방법
        * bootstrapping self hosting
            * master 없이 self hosting만 남는다.
            * (아…….. 설명이 무슨말인지 도통 못알아듣겠음)
        * kubernetes는 immutable 할까?
            * 오래된 k8s는 지우고, 새로운 클러스터를 만드는 방법으로 생각하고있음
        * 아마 linux kernel의 버전이 4.9여야 제공을 할것이다.
        * Q&A
            * hyper kit 위에 linux kit이 돌아가는데, hyper kit은 VM이라고 생각하면되고 & VM안에서 kubeadmin 커맨드 통해서 join하고
            * kubeadmin이 하는일이 이미지 떙겨오거나, certificate를 만드는데 <-- 이걸 손으로 한다면 kuberadmin이 없어도 됨
    * Q&A
        * 맥에서 네트워크에 접근할수없어서 vpan을 통해 네트워크를 관리하고 있음