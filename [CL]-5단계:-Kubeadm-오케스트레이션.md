<h1>1. 도입 배경 및 필요성</h1>
<h2>1.1 현재 구조의 한계</h2>
<h3>1.1.1 구조적 한계</h3>
<h3>현재 서비스 구조의 특징</h3>
<h3>구조</h3>
<ul>
<li>Frontend(Next) 서버 - ASG</li>
<li>Backend(Spring) 서버 - ASG</li>
<li>AI 서버 - ASG</li>
<li>Redis - 단일 EC2</li>
<li>MySQL - (RDS)</li>
<li>MongoDB - 단일 EC2</li>
<li>Kafka - 단일 EC2</li>
</ul>
<h3>장점</h3>
<p>현재 서비스는 Docker 컨테이너 이미지 기반으로 배포되어 있기 때문에 실행 환경이 이미지로 고정되어 개발과 운영 환경 일관성을 확보</p>
<p>ALB를 통해 트래픽을 여러 인스턴스로 분산하고, ASG를 통해 트래픽 지표 기반 자동 확장 및 헬스체크 실패 인스턴스 자동 교체로 가용성을 확보</p>
<p>서비스별로 인스턴스 분리로 독립적으로 관리 및 배포 가능</p>
<hr>
<h3>단점</h3>
<p>ASG가 인스턴스 단위로 생성, 삭제하기 때문에 높은 트래픽에 유연하게 대응하기 어려움</p>
<p>추후 서비스 수가 증가하게 되면서(MQ, MongoDB, Vector DB..) 각 서비스의 워크로드나 운영 요구사항이 다양해질 수록 인스턴스 단위의 서버 운영은 한계가 존재</p>
<p>오케스트레이션 계층이 없어 스케일, 복구, 배포가 인스턴스 단위에 묶이게 되고 배포, 롤백, 헬스체크, 트래픽 투입같은 운영 정책을 서비스 단위로 표준화하기 어려움</p>
<p>따라서 특정 서비스만 독립적으로 확장, 복구, 배포하는 서비스 단위 운영 자동화 적용이 제한</p>
<hr>
<h3>1.1.2 운영 단위 한계</h3>
<h3>운영단위 비교</h3>
<p>현재 서비스 구조는 1개의 서비스가 1개의 인스턴스에 속함</p>
<p>관리가 용이하다는 장점이 있기는 하지만 인스턴스 단위로 확장, 축소가 일어나기 때문에 트래픽에 빠르게 대응하기 어려움</p>
<p>특히, 순간 트래픽이 몰릴 수 있는 damo 서비스 특성 상 이러한 단점은 치명적</p>
<p>인스턴스</p>
<ul>
<li>인스턴스 부팅 → User Data → 애플리케이션 실행 → 헬스체크 → 라우팅</li>
<li>일반적으로 2~3분 정도 소요</li>
</ul>
<p>컨테이너</p>
<ul>
<li>동일한 워커 노드 상에서 컨테이너 스케쥴링을 통해 수십 초 내에 확장, 축소 가능</li>
</ul>
<hr>
<h3>1.1.3 자동 복구 한계</h3>
<p>현재 FE, BE, AI 서버는 각각 ASG를 통하여 트래픽에 대응하고 있음</p>
<p>ASG는 인스턴스 자체 다운에 대한 대비에 유용하지만</p>
<p>인스턴스는 정상인 상태에서 애플리케이션 서버 자체가 장애인 상황에 대해서는 대응이 어려움</p>
<p>ALB를 활용하여 트래픽에서 제외시킬 수는 있지만 복구는 자동으로 진행되지 않음</p>
<p>즉, 수동으로 조치가 필요하게 되고 장애 발생부터 복구까지의 걸리는 시간이 오래 걸리게 됨</p>
<hr>
<h2>1.2 오케스트레이션이 필요한 이유</h2>
<p>위에서 언급된 현재 구조의 문제점의 원인은 서비스를 인스턴스에 고정시키는 구조 자체의 문제에서 나옴</p>
<p>따라서 컨테이너 오케스트레이션을 도입하여 인스턴스가 아닌 서비스로 운영 단위를 변경 함으로써 해결</p>
<hr>
<h3>1.2.1 운영 단위 전환 필요</h3>
<p>오케스트레이션 도구의 주 역할은 인프라 위에 서비스를 유연하게 배치하고 관리하며 서비스 단위로 배치, 확장, 축소를 가능하게 하는 것</p>
<p>운영 단위가 인스턴스에서 서비스로 전환할 때의 장점</p>
<ul>
<li>확장 속도 개선
<ul>
<li>인스턴스 실행, 초기화가 필요하지 않음</li>
<li>미리 확보한 노드 자원 안에서 서비스 복제가 가능</li>
</ul>
</li>
<li>정책 기반 운영 가능
<ul>
<li>CPU/Memory 같은 Metric 뿐만 아니라 요청 수, 큐 길이 등 서비스 성격에 맞춘 지표로 확장 가능</li>
<li>장애 시에도 서비스 단위로 재시작/재배치 같은 정책 적용 가능</li>
<li>ASG도 지표 기반 스케일링은 가능하지만, 실행 단위가 인스턴스라 서비스 A만 독립 확장/축소하려면 서비스별 ASG 분리, drain 처리, 종료 제어 등 운영 복잡도가 커짐</li>
<li>오케스트레이션은 실행 단위를 서비스로 가져와 서비스별 상이한 기준을 유지하면서도 적용, 관측 방식 표준화 가능</li>
</ul>
</li>
</ul>
<h3>1.2.2 배치, 배포, 롤백의 표준화</h3>
<p>현재 구조는 Docker 컨테이너 단위로는 어느 정도 표준화되어 있음</p>
<p>그러나 실제 운영 단계의 배치, 배포, 롤백 절차는 스크립트, 서버별 설정, 개발자 판단에 의존해 서비스별로 달라지기 쉬움</p>
<p>서비스 수가 늘수록 각 서비스별 편차가 생기게 되며 결과적으로 운영 안정성과 재현성이 떨어질 수 있음</p>
<p>오케스트레이션 도구를 도입하면, 운영을 명령을 실행 방식이 아니라 원하는 상태를 YAML 기반의 선언형 운영 방식으로 표준화 가능</p>
<hr>
<ul>
<li>
<p>배치 표준화</p>
<ul>
<li>
<p>서비스가 어떠한 형태로 떠야 하는지를 YAML로 선언</p>
</li>
<li>
<p>이후에는 특정 서버를 지정하거나 인스턴스를 직접 고르는 대신 오케스트레이터가 클러스터 자원을 기준으로 자동 배치</p>
</li>
<li>
<p>노드가 추가되거나 장애로 일부 노드가 이탈하더라도 선언된 상태를 기준으로 서비스를 자동으로 재배치해 동일한 상태를 유지</p>
</li>
<li>
<p>예시</p>
<pre><code class="language-yaml">apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: backend:v1.1.0
</code></pre>
</li>
</ul>
</li>
<li>
<p>배포, 롤백 표준화</p>
<ul>
<li>
<p>서비스별로 특정 서버에 접속해서 어떤 스크립트를 실행하는 것 아니라 전체 서비스가 동일한 방식으로 업데이트 진행</p>
</li>
<li>
<p>예시</p>
<pre><code class="language-bash">kubectl apply -f &lt;resource&gt;.yaml
kubectl rollout status deployment/&lt;name&gt;
kubectl rollout undo deployment/&lt;name&gt;
</code></pre>
</li>
</ul>
</li>
<li>
<p>복구 표준화</p>
<ul>
<li>장애 대응이 운영자의 판단하에 수동 재 시작에 의존하지 않고, 헬스체크/재시작 정책에 따라 자동으로 복구</li>
<li>컨테이너가 죽으면 재시작, 노드 장애가 발생하면 다른 노드로 재 배치되는 등 서비스 단위로 일관된 복구 모델을 적용 가능</li>
</ul>
</li>
</ul>
<h3>1.2.3 Self-Healing</h3>
<p>위에서 언급한 현재 구조의 문제점 중 하나인 자동화된 Self-Healing 부재를 해결 가능</p>
<p>현재 구조에서도 인스턴스 단위로 헬스체크나 롤백 스크립트를 통해 부분적인 자동 복구는 가능함</p>
<p>하지만 해당 방식은 서비스가 늘어날수록 다음 문제가 발생 가능</p>
<ul>
<li>서비스별로 스크립트/복구 기준이 달라져 운영 절차가 파편화</li>
<li>장애 유형이 다양해질수록 예외 처리가 늘어나 유지보수 비용이 서비스 수에 비례해 증가</li>
<li>인스턴스는 살아있지만 서비스는 비정상인 상황을 일관되게 감지하고 복구하기 어려움</li>
</ul>
<p>오케스트레이션 도구 도입으로 인한 Self-Healing 방식의 전환</p>
<ul>
<li>서비스가 정상 동작하는가</li>
<li>플랫폼이 readiness/liveness와 같은 서비스 상태를 지속적으로 관측</li>
<li>비정상 감지 시 해당 서비스만 자동 재시작, 필요 시 다른 노드로 재배치</li>
</ul>
<p>즉, Self-Healing을 개발자가 아니라 플랫폼이 기본적으로 제공하는 복구 메커니즘으로 처리 가능</p>
<h2>1.3 <strong>Kubernetes</strong></h2>
<p>오케스트레이션 도구에는 여러가지 선택지가 존재</p>
<ul>
<li>Docker Swarm
<ul>
<li>Docker에서 기본 제공되는 간단한 오케스트레이션 도구</li>
<li>설정과 사용이 단순해 소규모 환경에는 적합</li>
<li>서비스 수 증가와 복잡한 운영 시나리오를 다루기에는 기능적 한계가 존재하며 확장성 부족</li>
</ul>
</li>
<li>Red Hat OpenShift
<ul>
<li>엔터프라이즈 환경에 특화된 관리형 Kubernetes 플랫폼</li>
<li>강력한 보안, 운영 기능을 제공</li>
<li>높은 초기 비용과 학습 난이도, Red Hat 생태계 의존성이 큼</li>
</ul>
</li>
<li>Kubernetes
<ul>
<li>YAML 기반 선언형 구성으로 배치, 확장, 복구 정책을 코드로 표준화 가능</li>
<li>서비스 단위의 스케일링, 복구, 배포 기능이 플랫폼 레벨에서 기본 제공</li>
<li>대규모 서비스 운영에서 사실상 표준으로 자리 잡은 생태계를 보유</li>
</ul>
</li>
</ul>
<p>따라서 서비스 수가 늘고 자원, 트래픽, 운영 정책 등 서비스별 요구사항이 다양해지는 상황에서 Kubernetes는 사실상 업계 표준으로 자리 잡은 오케스트레이션 플랫폼으로서 가장 적합한 선택지</p>
<hr>
<h2>1.4 Kubeadm</h2>
<p>Kubernates 환경을 구성하는데 있어 크게 관리형과 구성형이 존재</p>
<p>특정 벤더에 종속되지 않으면서 자체적으로 통제하며 Kubernates 학습 및 도입에 집중하기 위해 구성형 선택</p>
<h3>1.4.1 관리형 구성형 비교</h3>

구분 | 관리형 (Managed) | 구성형 (Configurable)
-- | -- | --
대표 도구 | AWS EKS, GCP GKE, Azure AKS | kubeadm
제어 평면 관리(Control Plane) | 벤더 전담, 사용자는 마스터 노드 접근 불가 | 사용자 관리, etcd, API 서버 직접 세팅
안정성 특징 | Control Plane 장애 원인 분석 및 조치 범위가 벤더에 의존 | 장애 시 즉각 개입 및 튜닝 가능
설치 난이도 | 클릭 몇 번으로 설치 가능 | OS 설정부터 인증서, 네트워크까지 수동
커스터마이징 | 특정 플러그인 강제, 옵션 수정 불가 | 무제한 (Full Control)커널 파라미터, etcd 튜닝 등 자유
벤더 종속성 | 특정 클라우드 기능에 강하게 결합됨 | (Cloud Agnostic)표준 규격으로 어디든 이식 가능
비용 구조 | Cluster 관리비 + 리소스 비용 | 순수 인프라 리소스 비용만 발생
주요 리스크 | 원인 불명의 간헐적 장애 대응 불가 | 운영자의 숙련도가 낮으면 장애 빈발


<h3>1.4.2 구성형(kubeadm) 선택 이유</h3>
<ol>
<li>인프라 제어권 확보 및 재해 복구 유연성 극대화
<ul>
<li>AWS EKS과 같은 관리형 서비스는 편의성을 제공하지만, 해당 플랫폼의 독점적 기능에 깊게 결합됨</li>
<li>이러한 특징은 다른 CSP나 온프레미스로의 이전을 방해하는 가장 큰 요소
<ul>
<li>kubeadm은 CNCF 표준을 준수한 쿠버네티스 클러스터 구축의 표준</li>
<li>작성된 인프라 코드는 AWS 뿐만 아니라 GCP, Azure등 물리적 환경에 구애 받지 않고 즉시 배포 가능</li>
<li>특정 벤더의 대규모 장애 상황에서도 서비스 연속성을 보장할 수 있는 가장 강력한 재해 복구 전략</li>
</ul>
</li>
</ul>
</li>
<li>리소스 효율화 및 아키텍처 일관성 유지
<ul>
<li>EKS는 클러스터 단위로 고정 관리비가 발생함 → 최소 약 $73/month</li>
<li>개발/스테이징/프로덕션처럼 환경을 분리할수록, 필요한 만큼만 조금씩 늘리기보다는 환경을 하나 추가하는 순간 고정 비용이 세트로 증가해 비용 부담 증가</li>
<li>반면 kubeadm은 오픈소스 기반으로 별도의 라이선스 및 클러스터 관리비가 없음</li>
<li>비용은 사실상 워커 노드 등 순수 인프라 리소스에 집중
<ul>
<li>절감된 비용은 워커 노드 스펙 업, 다중 AZ/이중화, 캐시, DB 성능 강화 등 실제 서비스 처리량에 직결되는 영역에 재 투자 가능</li>
<li>또한 로컬 개발 환경, CI 파이프라인, 운영 환경까지 동일한 kubeadm 운영 방식으로 재현하여 환경 불일치 리스크를 구조적으로 줄일 수 있음</li>
</ul>
</li>
</ul>
</li>
<li>학습 및 EKS 전환 용이
<ul>
<li>팀원들의 Kubernetes에 대한 경험이 없기 때문에 학습 관점에서 직접적으로 제공되는 서비스보다는 kubeadm을 통해 Kubernetes 아키텍처를 직접 구축해보는 것이 도움이 된다고 결정</li>
<li>kubeadm을 활용해 Kubernetes 아키텍처 구축이 완료되면 관리형 서비스로의 전환은 어렵지 않다고 판단</li>
</ul>
</li>
<li>Kubernetes 학습 및 EKS 전환 용이
<ul>
<li>팀 내 Kubernetes 경험이 부족하므로, 초기에는 kubeadm 기반으로 클러스터를 직접 구성하며 컨트롤 플레인, 네트워킹, Ingress등 Kubernates 핵심 요소를 학습하고 운영 관점을 확보</li>
<li>이는 향후 장애 분석과 운영 자동화 설계 역량으로 이어질 수 있음</li>
</ul>
</li>
<li>필요시 EKS 전환 용이
<ul>
<li>kubeadm과 EKS는 모두 Kubernetes 표준 리소스와 운영 인터페이스가 동일하므로, 클러스터를 구성한 뒤에는 매니페스트와 운영 표준을 그대로 재사용할 수 있음</li>
<li>따라서 추후에 EKS 전환 필요 시 “kubeadm 기반 Kubernetes 학습 → EKS 기반 운영 부담 절감” 단계적 전환 전략으로 접근할 수 있음</li>
</ul>
</li>
</ol>

# 2. 클러스터 아키텍처
<img width="594" height="670" alt="스크린샷 2026-03-05 오후 2 42 05" src="https://github.com/user-attachments/assets/815360b1-22d7-4ca4-bef2-c5e475d9af6f" />


### **2.1 데이터 흐름**

사용자 요청부터 데이터 처리, 그리고 외부 AI 연동 2가지 트래픽 흐름 정리

**2.2.1 사용자 서비스 트래픽 (Inbound Path)**

사용자가 웹에 접속하여 백엔드 API를 호출하는 경로

1. **User Access**
    - 사용자가 웹 도메인으로 접속
2. **CDN, DNS:** 
    - `Route 53`을 거쳐 `CloudFront`가 정적 리소스의 경우 S3, 그 외 동적 요청의 경우 ALB로 전송
3. **Application Load Balancer**
    - 동적 요청은 `AWS ALB`로 전달됨
    - ALB는 APP pod가 위치한 워커 노드에 트래픽 전달
4. **Cluster Entry**
    - ALB는 워커 노드의 `NodePort(30080)`로 트래픽을 전달
5. **Ingress Routing**
    - `Nginx Ingress Controller`가 패킷을 수신하여 경로(/api, /ai 등)를 분석하여 내부 Service로 라우팅
6. **Application Processing**
    - BE, FE, AI 각 파드가 요청 처리
7. **Persistence**
    - 데이터 저장이 필요한 경우 `Private Subnet`의 `RDS(MySQL)`
    - 또는 설계상 DB Node에 올라가는 Pod(Kafka, MongoDB, Redis..)에 내부적으로 접근

---

**2.1.2 AI 추천 트래픽**

RunPod 기반 회식 추천 요청

1. **Aysnc Trigger**
    - `Backend` 에서 Kafka에 회식 추천 Topic Produce - (Non-blocking)
2. **Faststream:** 
    - `Faststream` 은 내부적으로 Kafka에서 회식 추천 Consume
    - 추천 로직을 검수하고  사용자 페르소나를 기반으로 실제 추천 로직 Produce
3. **External Inference**
    - `RunPod` 은 실제 추천 로직 이벤트를 Consume
4. **RunPod Ingress**
    - `RunPod` 은 Kafka 서비스를 바라보는 NLB를 통해 Kafka 서비스에 접근
5. **Runpod Result Callback**
    - `RunPod` 서버가 요청을 처리하고 최종 응답을 이벤트(회식 확정)로 Produce
6. **Final Result Callback**
    - `Backend` 서버는 회식 확정 이벤트를 Consume
    - DB업데이트 및 최종 응답 반환

## 2.2 클러스터 토폴로지 및 노드 구성

### 2.2.1 노드 구성

- Master Node
    - 1대
    - Control Plane
    - AZ-A
    - 산정 근거
        - 단일 마스터 노드로 운영 및 비용 최소화
        - 추후 트래픽 증가 및 운영 완전 분리를 위한 Mulit 마스터 노드 확장
- Worker Node
    - 2대
    - 서비스 파드 실행
    - AZ-A, AZ-C
    - 산정 근거
        - 트래픽 분산과 클러스터 고가용성을 위한 multi AZ를 위한 최소 구성

---

### 2.2.2 노드 구성 이유

1) **V3 아키텍처 최소 구성**

    - Master Node 1대
        - 클러스터 상태 관리 및 제어
    - Worker Node 2대
        - 실제 서비스 실행 담당
2) **Master Node가 1대인 이유**

    V3 아키텍처는 Kubeadm 기반의 쿠버네티스 환경 구축이 목표

    초기 단계에서의 Multi Master Node 구성은 운영 복잡도가 상승함

    - 인증서 수명 관리 및 갱신
    - 장애 원인 추적이 어려움
    - etcd 클러스터 구성 및 합의(쿼럼) 관리 어려움

    k8s 학습 및 안정적인 아키텍처 구축 및 운영이 주요 목표인 만큼 단일 Master Node로 관련 경험을 확보한 이후에 추후 Master Node HA 확장을 계획

3) **Worker Node가 2대인 이유**
    
    트래픽 분산과 클러스터 고가용성을 위한 multi AZ를 위한 최소 구성
    
    단일 Worker Node로 구성 시 
    
    - 물리적인 단일 장애 지점이 생김
    - 리소스가 단일 인스턴스로 제한적이기 때문에 유연한 확장, 축소가 불가능
    
    Stateful, Stateless 서비스끼리 Worker Node를 분리하지 않는 이유
    
    - Stateless한 Application 서버들과 Stateful한 DB(Mongo, Redis)+Kafka 서버들을 각각 분리시 특정 Worker node가 죽어버리면 서비스 전체 다운
    - 동일한 특성의 서비스를 묶어버리면 Worker Node의 특정 리소스만 많이 쓸 확률이 높음
    - Pod의 자유로운 배치라는 특성이 없어짐
    
    추후 Worker Node 추가 계획

---
### 2.2.3 노드, 서비스 배치 전략

애플리케이션 서버는 `Replica: 2` 가 기본 설정 값

`podAntiAffinity`설정을 기반으로 배치

- 애플리케이션 서버, DB 서버 전부 Worker Node 분산 배치
- DB 서버는 우선 pod 1개로 시작. 추후 확장
- FE (Next.js) / BE (Spring):
    - Pod 수
        - 각 2개
    - 근거
        - SPOF를 예방하고 장애 발생 시 즉각적인 Failover 가능
        - 배포 시 파드를 하나씩 교체하는 롤링 업데이트 수행을 위해
    - 배치
        - `podAntiAffinity` + `preferredDuring..` 을 통해 같은 pod 끼리는 Worker Node 분산 배치
        - 아직 Worker Node는 2개이고 pod는 경우에 따라 2개 이상일 수 있기 때문에 `required`보다는 `preferred`로 설정
- AI(fastStream + asgi):
    - Pod 수
        - 2개
    - 근거:
        - 추천 로직 검수(신규 추천/재추천), 데이터 필터링, GPU 서버 연결 요청, 페르소나 업데이트, 영수증 검수 등 프로젝트 메인 로직을 담당
        - 그 만큼 메모리 점유 및 I/O 대기 시간을 상대적으로 높을 수 있기에 이를 미리 고려하여 동시에 수행 가능한 백그라운드 용량 확보
    - 배치
        - `podAntiAffinity` + `preferredDuring..` 을 통해 같은 pod 끼리는 Worker Node 분산 배치
        - 아직 Worker Node는 2개이고 pod는 경우에 따라 2개 이상일 수 있기 때문에 `required`보다는 `preferred`로 설정
- Kafka(kraft), MongoDB, Redis
    - Pod 수
        - 각 1개
        - 클러스터 도입 시 개수 확장
    - 근거
        - 아직 Multi 브로커 및 컨슈머, DB 분산 서버, Redis(Sentinel, 클러스터)에 대한 풀스택과의 결정이 정해지지 않음
        - 애플리케이션 서버와 다르게 상태가 중요한 서비스들인 만큼 분산에 대한 보수적인 접근
        - 추후 팀 전체적으로 특정 서비스의 분산을 결정하면 그 때 pod 수를 늘리는 방식으로 계획
    - 배치
        - `podAntiAffinity` + `preferredDuring..` 을 통해 같은 pod 끼리는 Worker Node 분산 배치
        - Stateful한 서비스들의 분산 배치는 추가 설계가 필요할 수 있어서 일단 pod 1개로 고정
            - 재배치에 의한 PV 연결
                - EBS, Ceph..
            - 각 서비스들의 Primary - Secondary 설정
- 예시
```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - backend
          topologyKey: kubernetes.io/hostname
```


<h3>2.2.4 서비스 리소스 할당</h3>
<p><strong>메모리 및 CPU 측정</strong></p>
<ul>
<li>
<p>be, fe, ai는 dev 서버에서 메모리 측정 (prod 서버 정비중)</p>
</li>
<li>
<p>mongodb, redis, kafka는 따로 idle 상태만 정한 후</p>
</li>
<li>
<p>mongodb, redis만 실 데이터를 dev 서버에서 측정</p>
</li>
<li>
<p>be</p>
<img width="1788" height="192" alt="image" src="https://github.com/user-attachments/assets/8638ce1c-cafa-4b98-a178-a427fc3f6e4f" />
</li>
<li>
<p>fe</p>
<img width="1604" height="186" alt="image" src="https://github.com/user-attachments/assets/086f86b8-a01b-40c4-a910-b6e22f9cb402" />
</li>
<li>
<p>ai</p>
<img width="1776" height="190" alt="image" src="https://github.com/user-attachments/assets/9be1da6b-f530-4d62-b65c-390181759741" />
</li>
<li>
<p>db+kafka (idle)</p>
<details>
<summary>docker-compose.yml</summary>
<div markdown="1">
<pre><code class="language-bash">services:
  mongodb:
    image: mongo:7.0
    container_name: mongodb
    ports:
      - &quot;27017:27017&quot;
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: passWord
    volumes:
      - mongodb_data:/data/db

  redis:
    image: redis:7.2-alpine
    container_name: redis
    ports:
      - &quot;6379:6379&quot;

  kafka-kraft:
    image: confluentinc/cp-kafka:8.1.1
    container_name: kafka-kraft
    ports:
      - &quot;9092:9092&quot;
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka-kraft:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENERS: PLAINTEXT://kafka-kraft:29092,CONTROLLER://kafka-kraft:29093,PLAINTEXT_HOST://0.0.0.0:9092
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-kraft:29093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk

volumes:
  mongodb_data:
</code></pre>
</div>
</details>
<img width="1002" height="100" alt="image" src="https://github.com/user-attachments/assets/b132fe49-1384-4fb9-941c-569e7e53d7c8" />
<img width="1534" height="132" alt="image" src="https://github.com/user-attachments/assets/1c4d3e0d-78ae-4e1e-9045-c22d6770f04c" />
</li>
<li>
<p>mongodb data</p>
<img width="1078" height="372" alt="image" src="https://github.com/user-attachments/assets/437e4635-c648-4759-8194-7188482bdd02" />
</li>
<li>
<p>redis data</p>
<img width="1012" height="128" alt="image" src="https://github.com/user-attachments/assets/1297ab07-8191-487b-933f-97b3d8236cc8" />
</li>
</ul>
<hr>
<p><strong>리소스 요청·제한 및 노드 사이징</strong></p>
<p><strong>설계 원칙</strong></p>
<p>각 Pod 별로 적절하게 리소스를 할당하고 제한해야 Worker Node 안에서 효율적인 리소스 활용 가능. 너무 타이트하거나 너무 여유롭게 설정하면 서비스 운영 불편함 및 리소스 낭비가 발생할 수 있으므로 초기에 실측 기반으로 설정하고 운영하면서 지속적으로 튜닝</p>
<ul>
<li>CPU Limit을 너무 타이트하게 걸면 GC/이벤트루프/스레드 처리에서 쓰로틀링으로 p95/p99 지연이 급증할 수 있음</li>
<li>Spring/Node/Python 모두 메모리 Limit을 정했다면 앱 내부 힙/버퍼도 그에 맞게 같이 제한해야 함</li>
<li>메모리는 Limit을 넘으면 OOM Kill로 즉시 Pod가 종료됨</li>
<li>CPU는 Limit을 넘으면 쓰로틀링(느려짐)만 발생하고 Pod는 유지됨</li>
</ul>
<hr>
<p><strong>서비스별 Request / Limit</strong></p>
<p><strong>1. FE (Next.js)</strong></p>
<p><strong>실측</strong>: 170MiB (idle)</p>
<p>Node 기반으로 순간 CPU 스파이크가 발생하며, 메모리는 비교적 안정적. 단 SSR과 이미지 최적화 로직이 서버에서 실행되므로 CPU 활용도가 높은 편</p>

리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 200m | 1000m | SSR 렌더링이 CPU 바운드. 순간 스파이크에 대비하여 Limit을 Request의 5배로 설정. 부하 테스트에서 FE가 BE보다 먼저 CPU 부하가 걸린 것을 반영
Memory | 170Mi | 512Mi | 실측 170Mi 기준. SSR 동시 요청 시 증가하지만 렌더링 후 즉시 해제되어 스파이크가 크지 않음. 3배 여유

<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">env:
  - name: NODE_OPTIONS
    value: &quot;--max-old-space-size=384&quot;
</code></pre>
<p>JS 힙을 Memory Limit(512Mi)의 약 75%로 제한. 나머지는 힙 외 영역(버퍼, 네이티브, 스레드 등)이 사용</p>
<hr>
<p><strong>2. BE (Spring Boot)</strong></p>
<p><strong>실측</strong>: 624MiB (idle)</p>
<p>JVM 기반으로 idle 시점에 이미 힙 메모리를 상당량 점유. CPU를 잘 사용하는 편이며 GC/스레드 처리 때문에 CPU 쓰로틀링이 응답 지연에 직접 영향</p>

리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 500m | 2000m | API 요청 처리 + DB 쿼리 + GC 동시 수행. 쓰로틀링 시 GC 지연이 응답 지연으로 이어지므로 Limit을 여유 있게 설정
Memory | 624Mi | 1.5Gi | 실측 624Mi. JVM 힙 증가 + GC 전 객체 누적 + 네이티브 메모리(NIO 버퍼, 스레드 스택) 감안하여 약 2.4배


<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">env:
  - name: JAVA_TOOL_OPTIONS
    value: &quot;-XX:MaxRAMPercentage=70 -XX:InitialRAMPercentage=50 -XX:+UseContainerSupport&quot;
</code></pre>

JVM 옵션 | 설명
-- | --
MaxRAMPercentage=70 | 컨테이너 메모리의 70%를 최대 힙(Xmx)으로 설정. 나머지 30%는 네이티브 버퍼, 스레드 스택 등이 사용
InitialRAMPercentage=50 | 시작 시 힙(Xms)을 50%로 설정. 초기 GC 부담 감소
UseContainerSupport | JVM이 컨테이너 cgroup 제한을 인식하여 힙/GC/스레드를 컨테이너 기준으로 계산


<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">environment:
  KAFKA_HEAP_OPTS: &quot;-Xms1g -Xmx1g&quot;
</code></pre>
<p>Limit 3Gi 중 힙 1Gi, 나머지 2Gi는 OS 페이지캐시가 활용. 페이지캐시가 넉넉할수록 컨슈머 읽기 시 디스크 I/O 감소</p>
<hr>
<p><strong>3. AI (FastStream + ASGI)</strong></p>
<p><strong>실측</strong>: 157.5MiB (idle)</p>
<p>Python 기반으로 기본적으로 가벼움. 실제 LLM 추론은 RunPod(GPU)에서 처리되므로 AI Pod는 Kafka 메시지 수신 → RunPod 요청 → 결과 대기의 오케스트레이터 역할. 단 워커 수/동시 처리/내부 전처리로 메모리가 뛸 수 있음</p>

리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 300m | 1500m | I/O 대기 위주이지만 데이터 전처리, 필터링, 페르소나 매칭 시 CPU 사용. ASGI 워커 수에 비례
Memory | 160Mi | 512Mi | 실측 157Mi. 추천 로직 실행 시 식당 데이터 로딩/필터링으로 스파이크 가능. 약 3배


<p><strong>추가 고려 사항</strong>:</p>
<ul>
<li>ASGI 워커를 늘리면 CPU/메모리 둘 다 비례 증가</li>
<li>워커 수를 2로 두면 Request도 그만큼 상향 필요</li>
</ul>
<hr>
<p><strong>4. Kafka (KRaft, 단일 브로커)</strong></p>
<p><strong>실측</strong>: 354.1MiB (idle)</p>
<p>JVM 기반으로 힙 + OS 페이지캐시가 핵심 메모리 소비 요인. 페이지캐시는 로그 세그먼트를 메모리에 캐시하여 컨슈머 읽기 성능을 높이므로 RAM이 여유로울수록 유리</p>

리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 500m | 2000m | 브로커 메시지 수신/전달, 로그 압축, 리플리케이션 처리. 메시지 처리량에 비례
Memory | 1Gi | 3Gi | 실측 354Mi이지만 JVM 힙(1~1.5Gi 권장) + OS 페이지캐시를 확보해야 Kafka 성능이 나옴. 힙은 Limit의 40~50%로 설정


<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">environment:
  KAFKA_HEAP_OPTS: &quot;-Xms1g -Xmx1g&quot;
</code></pre>
<p>Limit 3Gi 중 힙 1Gi, 나머지 2Gi는 OS 페이지캐시가 활용. 페이지캐시가 넉넉할수록 컨슈머 읽기 시 디스크 I/O 감소</p>
<hr>
<p><strong>5. MongoDB</strong></p>
<p><strong>실측</strong>: 71.3MiB (idle, 데이터 7MB)</p>
<p>WiredTiger 스토리지 엔진이 자주 조회되는 데이터를 메모리 캐시에 적재. 데이터가 쌓이면 캐시 크기가 비례하여 증가하므로 Limit을 타이트하게 잡으면 OOM 위험</p>


리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 500m | 2000m | 쿼리 처리, 인덱스 스캔, WiredTiger 압축/해제. 읽기 분산(Replica Set) 시 Secondary도 동일
Memory | 512Mi | 2Gi | 실측 71Mi이지만 현재 데이터가 7MB로 거의 빈 상태. 운영 시 WiredTiger 캐시가 데이터에 비례하여 증가. cacheSizeGB를 Limit에 맞춰 제한

<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">args: [&quot;--replSet&quot;, &quot;rs0&quot;, &quot;--wiredTigerCacheSizeGB&quot;, &quot;1&quot;]
</code></pre>
<p>Limit 2Gi 중 WiredTiger 캐시를 1Gi로 제한. 나머지는 연결 관리, 인덱스, 내부 버퍼 등이 사용. cacheSizeGB를 설정하지 않으면 WiredTiger가 가용 메모리의 50%를 자동으로 가져가서 OOM 위험</p>
<hr>
<p><strong>6. Redis</strong></p>
<p><strong>실측</strong>: 12.6MiB (idle, 데이터 1.7MB)</p>
<p>인메모리 DB로 저장 데이터가 곧 메모리 사용량. Request와 Limit을 같게 설정하여 메모리를 확실히 보장하고, 반드시 maxmemory를 설정하여 OOM 방지</p>

리소스 | Request | Limit | 산정 근거
-- | -- | -- | --
CPU | 100m | 500m | 단순 키-밸류 연산이라 CPU 사용량 낮음. 캐시 히트율이 높으면 거의 안 씀
Memory | 512Mi | 512Mi | Request = Limit으로 설정. 인메모리 DB 특성상 메모리가 보장되지 않으면 데이터 유실 위험. 실측 13Mi이지만 세션/캐시 데이터 증가 대비

<p>Redis는 Request = Limit을 같게 잡는 것이 운영 관례. 다른 Pod에 의해 메모리가 잠식되면 캐시 데이터가 eviction되거나 OOM으로 유실될 수 있음</p>
<p><strong>애플리케이션 튜닝</strong>:</p>
<pre><code class="language-yaml">args: [&quot;--maxmemory&quot;, &quot;450mb&quot;, &quot;--maxmemory-policy&quot;, &quot;allkeys-lru&quot;]
</code></pre>

설정 | 설명
-- | --
maxmemory 450mb | Limit(512Mi)의 약 88%. 나머지는 Redis 내부 오버헤드, 복제 버퍼 등
allkeys-lru | 메모리 한도 도달 시 가장 오래 안 쓴 키부터 자동 삭제. 캐시 용도에 적합

<hr>
<p><strong>리소스 설정 요약</strong></p>

서비스 | CPU Req | CPU Limit | Mem Req | Mem Limit | 주요 튜닝
-- | -- | -- | -- | -- | --
FE | 200m | 1000m | 170Mi | 512Mi | --max-old-space-size=384
BE | 500m | 2000m | 624Mi | 1.5Gi | MaxRAMPercentage=70, UseContainerSupport
AI | 300m | 1500m | 160Mi | 512Mi | ASGI 워커 수에 따라 조정
Kafka | 500m | 2000m | 1Gi | 3Gi | KAFKA_HEAP_OPTS="-Xms1g -Xmx1g"
MongoDB | 500m | 2000m | 512Mi | 2Gi | --wiredTigerCacheSizeGB 1
Redis | 100m | 500m | 512Mi | 512Mi | --maxmemory 450mb --maxmemory-policy allkeys-lru

### 2.2.5 노드 사이징

### Multi-AZ, 혼합 배치 (2노드)

```
Worker Node 1 (AZ-A)                    Worker Node 2 (AZ-C)
├── FE                                  ├── FE
├── BE                                  ├── BE
├── AI                                  ├── AI
├── MongoDB                             ├── MongoDB
├── Redis                               ├── Redis
├── Kafka                               ├── Kafka
└── Stateless + Stateful 혼합            └── Stateless + Stateful 혼합
```

### 구성 선택 근거

| 항목 | 선택 | 이유 |
| --- | --- | --- |
| AZ 구성 | **Multi-AZ** (AZ-A + AZ-C) |   • 한쪽 AZ 장애 시에도 다른 AZ에서 전체 서비스 유지 가능 |
| 배치 방식 | **혼합 배치** (Stateless + Stateful 동일 노드) |   • 워커 노드 2대 환경에서 역할 분리 시 한쪽 노드 장애 = 해당 역할 전체 다운
  • 혼합 배치로 양쪽 모두 전체 서비스를 보유하여 노드 장애 시 서비스 연속성 확보 |
| Replica 수 | 서비스당 1개 × 2노드 = 총 2개 |   • podAntiAffinity로 양쪽 노드에 분산 배치
  • 한쪽 장애 시 나머지 노드에서 서비스 유지 |

### 혼합 배치를 선택한 이유

```
역할 분리 (2노드):
  Worker 1 (App): FE, BE, AI          ← 죽으면 서비스 전체 다운
  Worker 2 (DB):  MongoDB, Redis, Kafka ← 죽으면 데이터 전체 다운
  → 어느 쪽이 죽어도 전체 장애

혼합 배치 (2노드):
  Worker 1: FE, BE, AI, MongoDB, Redis, Kafka
  Worker 2: FE, BE, AI, MongoDB, Redis, Kafka
  → 한쪽이 죽어도 나머지에 모든 서비스 존재 → 서비스 유지
```

역할 분리는 노드가 100대 이상인 대규모 클러스터에서 리소스 경합을 줄이기 위한 전략

2노드 환경에서는 오히려 SPOF(Single Point of Failure)를 만들기 때문에 혼합 배치가 적합

---

### Worker Node 1 (AZ-A) / Worker Node 2 (AZ-C) — 동일 구성

```
서비스 Request 합산:
  FE:          200m CPU,    170Mi
  BE:          500m CPU,    624Mi
  AI:          300m CPU,    160Mi
  Kafka:       500m CPU,   1024Mi
  MongoDB:     500m CPU,    512Mi
  Redis:       100m CPU,    512Mi
  ──────────────────────────────────
  합계:       2100m CPU,   3002Mi ≈ 2.93 GiB

서비스 Limit 합산:
  FE:         1000m CPU,    512Mi
  BE:         2000m CPU,   1536Mi
  AI:         1500m CPU,    512Mi
  Kafka:      2000m CPU,   3072Mi
  MongoDB:    2000m CPU,   2048Mi
  Redis:       500m CPU,    512Mi
  ──────────────────────────────────
  합계:       9000m CPU,   8192Mi = 8.0 GiB

K8s 시스템 (kubelet, kube-proxy, Calico, Ingress): ~500m CPU, ~1.0 GiB
(클러스터 구축 후 실측값으로 교체 예정)

Request 기준: 2.6 vCPU,  3.93 GiB
Limit 기준:   9.5 vCPU,  9.0 GiB
여유분 30%:   Limit × 1.3 = ~11.7 GiB

→ 최소 4 vCPU, 16 GiB 이상
```

### 인스턴스 타입 선정

| 노드 | AZ | 인스턴스 | vCPU | 메모리 | 가격/hr | 선정 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| Worker 1 | AZ-A | t4g.xlarge | 4 | 16 GiB | $0.1734 |   • CPU Request 2.6 vCPU로 t3.large(2 vCPU) 불가 
  • Kafka 페이지캐시 + MongoDB WiredTiger 캐시를 위한 메모리 여유 확보 |
| Worker 2 | AZ-C | t4g.xlarge | 4 | 16 GiB | $0.1734 |   • Worker 1과 동일 구성
  • 양쪽 동일 스펙으로 운영 단순화 |

### 월 비용

```
Worker 1: t4g.xlarge (Ubuntu Pro)  $0.1734/hr
Worker 2: t4g.xlarge (Ubuntu Pro)  $0.1734/hr
────────────────────────────────────────────
합계:     $0.3468/hr × 730hr = ~$253/월
```

### HPA 스케일업 시 여유 공간

```
각 Worker Node (16 GiB):
  현재 사용: 8.0 GiB (Limit 기준) + 1.0 GiB (시스템) = 9.0 GiB
  남는 공간: ~7.0 GiB

  스케줄러는 Request 기준으로 배치:
    현재 Request: 2.93 GiB + 1.0 GiB (시스템) = 3.93 GiB
    남는 공간: ~12 GiB (Request 기준) → 스케줄링 여유 충분

  HPA로 추가 가능 (한 노드 기준):
    FE 1개 추가:  170Mi Request
    BE 1개 추가:  624Mi Request
    AI 1개 추가:  160Mi Request
    → 전부 1개씩 추가해도 954Mi → 충분한 여유
```

## 2.3 클러스터 구성 기술 선택 이유

### 2.3.1 CNI 선정

CNI 비교

1. Calico
    - **동작 방식**
        - BGP 기반 라우팅으로 Pod/Service 트래픽 경로를 제어하고, 정교한 네트워크 정책(보안) 적용이 가능
    - **장점**
        - 환경 독립성
            - AWS / Google Cloud / 온프레미스(IDC) 등 인프라가 달라도 동작 방식이 크게 바뀌지 않아, kubeadm 선택 이유 중 하나였던 이식성과 잘 맞음
        - 낮은 CPU 비용
            - VXLAN 같은 오버레이로 패킷을 감싸지 않고(L3 그대로) 전달하므로 캡슐화/비캡슐화 비용이 거의 없음
        - 대역폭 효율
            - 추가 헤더가 붙지 않아 오버헤드가 적고, 회선 대역폭 활용률이 높음
    - **단점**
        - **운영 난이도 증가**
            - 클러스터가 커지거나 네트워크 토폴로지가 복잡해지면 BGP 피어링/라우팅 이슈가 발생했을 때 원인 파악이 어려워지고 대응 난이도가 급격히 올라갈 수 있음
        - 규모 커질수록 비용 증가
            - 정책, 규칙 수가 매우 많아지면 패킷 처리 경로에서 CPU 오버헤드**가 누적**되어 성능 저하로 이어질 수 있음

---

2. Flannel
    - **동작 방식**
        - 오래전부터 널리 쓰인 단순 CNI
        - 보통 VXLAN 오버레이로 노드들을 하나의 동일 네트워크처럼 연결하는 방식(L2처럼 보이게 구성).
    - **장점**
        - 도입 난이도 쉬움
            - 구성 요소가 단순해서 초기 세팅/운영 진입장벽이 낮음
        - 가벼움
            - 기능이 제한적인 만큼 리소스 사용량도 비교적 적음
    - **단점**
        - 성능 저하 가능
            - VXLAN 캡슐화/비캡슐화 오버헤드가 생겨, 트래픽이 많아질수록 성능이 떨어짐
        - 보안 정책 한계
            - 기본적으로 NetworkPolicy를 지원하지 않거나 제한적으로 지원하기 때문에 보안 통제가 약해지고, 별도 대안이 필요

---

3. Cilium

- **동작 방식**
    - eBPF 기반 CN**I**로, 차세대 CNI로 많이 언급됨
    - 커널 레벨에서 트래픽을 처리/제어하는 구조
- **장점**
    - 높은 처리 성능
        - iptables 경로 의존을 줄이고 커널에서 직접 처리하는 흐름이라, 고부하 환경에서 강점이 큼.
    - 관찰성(Observability)
        - Hubble로 어떤 파드가 어디와 통신하는지를 흐름 단위로 시각화/추적하기 쉬움
- **단점**
    - 러닝커브가 높음
        - 기능이 풍부한 만큼 개념(정책, eBPF 동작, 트러블슈팅)이 어렵고 운영 난이도가 상승
    - 커널 제약
        - eBPF 기능을 제대로 쓰려면 일정 수준 이상의 Linux 커널 요구사항을 만족해야 하고, 환경에 따라 호환성 점검이 필요

Calico 선정

1. 운영 안정성, 성능 관점의 타협점
    - Calico의 BGP 기반 라우팅은 오버레이를 사용하지 않아 성능적인 이점을 가져갈 수 있음
    - 다만 운영, 설정 난이도가 높음
        - BGP 피어링/라우팅 설정이 필요
        - 추후 DB, 카프카 서비스의 클러스터 도입으로 pod가 늘어날 수록 추가 설정 난이도가 높아짐
        - AWS 같은 클라우드 서비스 내에서 L2 네트워크 설정을 하기 어려움
    - 따라서 Calico를 VXLAN 모드로 사용하면서 성능은 포기하더라도 운영 난이도 이점을 챙김
    - `VXLANCrossSubnet` 모드 사용
        - 같은 서브넷 안에서는 불 필요하게 캡슐화를 진행하지 않고 서브넷 간 통신에서만 캡슐화를 진행
        - 일반 VXLAN 모드 보다 성능적으로 이점

2. 유연한 보안 통제(NetworkPolicy) 가능 
    - 클러스터는 Pod 간 통신이 기본적으로 열려 있음 - flat network
    - 이러한 특징은 내부 침해/오용 시 피해 범위가 커질 수 있으며 보안적으로도 적합하지 않음
    - Calico는 Kubernetes NetworkPolicy를 안정적으로 지원함
        - 네임스페이스 단위 격리
        - 필요한 트래픽만 허용(deny-all → allow-list)하는 기본 보안 모델을 적용하기 좋음
    - 반면 Flannel은 기본 구성만으로는 NetworkPolicy가 약하거나 별도 컴포넌트가 필요
        - CNI 자체는 단순하지만 보안은 다른 걸로 해결하는 구조가 되어 운영 복잡도가 오히려 늘어날 수 있음

3. 클라우드 이식성
    - 장기적으로는 kubeadm 기반 구성 자체가 이식성을 갖는 방향
        - Calico처럼 인프라가 달라도 동작 방식이 크게 바뀌지 않는 CNI는 결이 맞음
    - 다만 현재는 AWS 고정 운영
        - 이식성은 선택 근거의 주요한 이유 라기보다는 추가 이점

---

### 2.3.2 Ingress Controller

Nginx Ingress Controller 선정 이유


**1. 트래픽 제어 책임을 클러스터 내부에 위치**

AWS Load Balancer Controller는 Ingress 리소스를 트리거로 Amazon Web Services의 ALB 구성요소(Listener/Rule/Target Group 등)를 동적으로 생성하고 갱신하는 모델

이 방식은 편리하지만, 다음과 같은 운영 특성이 발생

- Ingress 변경이 곧바로 클러스터 외부(ALB)의 설정 변경으로 이어짐
- 트래픽 제어 로직이 Kubernetes(Ingress) + AWS(ALB 설정) 두 영역에 걸쳐 분산
- 장애 발생 시 원인 분석 범위가 클러스터 내부 + AWS 인프라 계층까지 확장
    
    예시: Ingress는 정상인데 ALB 규칙/헬스체크/타겟 등록 상태가 문제인 케이스)
    

반면 Nginx Ingress Controller는 Ingress/ConfigMap/Secret만으로 라우팅, 리다이렉션, 헤더 제어 등 트래픽 정책을 결정되고 실제 처리 로직이 클러스터 내부의 Nginx Pod에 할당됨

- 제어
    - Ingress/ConfigMap/Secret
- 데이터
    - Nginx Pod가 직접 트래픽 처리
- 추적 흐름
    - Ingress → Nginx 설정 → Service/Pod

즉, 트래픽 정책의 책임이 클러스터 내부 한 곳에 고정될 수 있기 때문에 운영 시 관측이나 분석 경로가 단순해지고, 변경에 따른 영향도 어느 정도 예측이 가능

**2. kubeadm 기반 운영**

V3 아키텍처는 AWS 관리형 Kubernetes가 아니라 kubeadm 기반 자체 클러스터를 운영

이 상황에서 트래픽 제어가 외부 컨트롤러와 클라우드 IAM/리소스 자동화에 깊게 의존하게되면

결과적으로 운영 모델이 특정 클라우드의 동작 방식에 더 강하게 결합된다고 판단

- AWS Load Balancer Controller
    - 컨트롤러 운영과 권한(IAM) 부여가 필수
    - 트래픽 경로의 핵심이 클러스터 밖 변화에 의해 좌우될 수 있음
- Nginx Ingress Controller
    - 트래픽 정책과 운영 주체가 Kubernetes 리소스 중심으로 유지
    - 동일한 Ingress 모델을 타 클라우드/온프레미스에서도 그대로 재현하기 쉬움
    - 클러스터 내부 중심 운영이라는 kubeadm 선택의 목적과 잘 맞음

### 2.3.3 Helm + ArgoCD

아키텍처 전체 구성을 크게 바꾸는 만큼 CI/CD의 변화도 필요

CI는 GitHub Actions로 유지하면서 CD는 Helm + ArgoCD 기반의 GitOps/선언형 모델로 전환

---
### 1) 스크립트 기반 CD만으로 부족한 이유

GitHub Actions 기반 CD는 보통 명령 실행흐름으로 진행

- 배포 명령을 실행한다
- 실행 시점에 성공 및 실패 여부는 알 수 있지만
- 시간이 지나면서 발생하는 수동 변경, 노드 교체, 장애로 인한 상태 이탈까지 자동으로 체크하지는 못함

반면 Kubernetes는 기본적으로 선언형(Declarative) 시스템

- 클러스터는 이 상태여야 한다를 정의했다면 Kubernates가 실제 상태를 지속적으로 체크하면서 해당 상태를 맞추도록 동작
- 실제 상태가 달라지면 컨트롤러가 수렴시키는 구조

즉, 스크립트만으로 CD를 구성하면 Kubernetes의 강점인 상태 수렴/복원 메커니즘을 운영 단계에서 충분히 활용하기 어려움

---

### 2) ArgoCD를 선택한 이유

따라서 Kubernates 환경에서는 운영 상태를 지속적으로 수렴시키는 것이 중요

ArgoCD는 단순한 배포 도구가 아니라, Git에 정의된 Desired State로 클러스터를 계속 맞추는 상태 관리 도구에 가까움

- Git
    - 의도한 이상적 상태(Deployment/Service/Ingress 등)의 기준
- ArgoCD
    - 클러스터 상태를 상시 감시하고 Git과의 차이를 탐지
- 불일치 발생 시
    - 자동 동기화(Self-healing) 또는 알림으로 관리

이로 인해 얻을 수 있는 효과

- 한 번의 배포가 아니라 **운**영 중에도 상태 일관성을 보장
- 수동 수정이나 사고성 변경이 있어도 Git 기준으로 복원 가능
- kubeadm 기반 운영에서 중요한 상태 비교(현재 상태 vs 원하는 상태) 가능

---

### 3) Helm을 함께 쓰는 이유

서비스 단위 구성을 구조적으로 관리하기 위해

우리 서비스는 FE/BE/AI/Redis/DB/Kafka 등 워크로드가 많음

dev/prod에 따라 설정이 달라지며, HPA/Ingress/ConfigMap/Secret 등 리소스 조합도 복잡

이러한 부분을 순수 YAML로만 관리하게 되면

- 중복이 늘고
- 환경별 차이가 쉽게 어긋나고
- 배포 단위가 서비스보다는 YAML 파일 묶음이 되어 서비스 단위 관리가 어려워짐

Helm을 도입하면:

- 리소스를 서비스 단위로 패키징 가능
- `values`로 환경 별 설정을 분리
- 배포 단위를 파일이 아니라 서비스 단위로 정리 가능

## 2.4 HPA

<h3>2.4.1HPA (Horizontal Pod Autoscaler) 전략</h3>
<p><strong>HPA 적용 대상</strong></p>

서비스 | HPA 적용 | 이유
-- | -- | --
FE (Next.js) | 👌 | Stateless, 복제 가능
BE (Spring) | 👌 | Stateless, 복제 가능
AI (FastStream) | 👌 | Stateless, 복제 가능
MongoDB | 🚫 | Stateful, 데이터 동기화 없이 복제 불가. 스케일링 시 Replica Set 별도 구성 필요
Redis | 🚫 | Stateful, 인메모리 데이터 복제 불가. 스케일링 시 Sentinel/Cluster 별도 구성 필요
Kafka | 🚫 | Stateful, 단일 브로커 상태에서 복제 불가. 스케일링 시 Multi-Broker 별도 구성 필요

Stateful 서비스는 Pod 수를 늘려도 데이터가 동기화되지 않으므로 HPA 대상에서 제외. 각 서비스의 자체 분산 메커니즘이 필요하며, 현재는 단일 Pod로 운영

### 2.4.2 트래픽 패턴 분석

damo 서비스는 회식 장소 추천 앱으로, 다음과 같은 트래픽 패턴이 예상됨

<pre><code>시간대별 트래픽 예상:

09~11시  🟦🟦🟦       점심 번개 모임 생성 + 투표
11~13시  🟦🟦🟦🟦🟦🟦  점심 피크 (번개 모임 추천 요청 집중)
13~17시  🟦          평시
17~19시  🟦🟦🟦🟦🟦    저녁 회식 피크 (추천 결과 확인 + 식당 조회)
19~21시  🟦🟦         회식 후 영수증 OCR 업로드
</code></pre>

시간대 | 주요 부하 | 영향 서비스
-- | -- | --
오전 (09~11시) | 모임 생성, 참불 투표 | FE, BE
점심 피크 (11~13시) | 투표 마감 → 추천 요청 집중, 페이지 접속 폭주 | FE, BE, AI 전체
저녁 피크 (17~19시) | 추천 결과 확인, 식당 상세 조회 | FE, BE
저녁 이후 (19~21시) | 영수증 OCR 업로드 | AI


<hr>
<p><strong>서비스별 부하 특성 및 스케일링 기준</strong></p>
<p><strong>AI (FastStream) — 추천 기능 보호 (최우선)</strong></p>

항목 | 내용
-- | --
부하 특성 | Kafka에서 메시지 수신 → RunPod(GPU)에 추천/OCR 요청 → 결과 대기 및 반환. 실제 LLM 추론은 RunPod에서 실행되므로 AI Pod 자체는 I/O 대기 위주. Pod는 오케스트레이터 역할
트래픽 패턴 | 상시 호출이 아닌 이벤트 기반. 투표 마감 시 추천 요청 집중, 회식 후 영수증 OCR 집중
스케일링 기준 | CPU 사용률
임계값 | 60%
임계값 근거 | CPU 사용량 자체는 높지 않지만, 추천 기능은 서비스 핵심이므로 보수적으로 조기 감지. 투표 마감 후 동시 추천 요청에 빠르게 대응 필요

<p><strong>FE (Next.js) — 사용자 접속 폭주 대응</strong></p>

항목 | 내용
-- | --
부하 특성 | SSR 렌더링이 CPU 바운드. 동시 접속 수에 비례하여 부하 증가. 렌더링 완료 후 메모리 즉시 해제
트래픽 패턴 | 점심/저녁 피크에 동시 페이지 접속이 급증. 점심 번개 모임 기능으로 점심 피크가 더 높을 수 있음
스케일링 기준 | CPU 사용률
임계값 | 60%
임계값 근거 | 접속이 한꺼번에 몰리므로 70%까지 기다리면 이미 응답 지연 발생. 일찍 감지하여 선제 대응


<p><strong>BE (Spring) — API 요청 부하 대응</strong></p>

항목 | 내용
-- | --
부하 특성 | FE 요청에 비례하여 증가. DB 쿼리, 비즈니스 로직 포함으로 FE보다 요청당 처리 비용이 높음. JVM 기반으로 Pod당 메모리 사용량이 큼
트래픽 패턴 | FE 트래픽에 연동. 모임 생성, 투표, 식당 조회 등 다양한 API 호출
스케일링 기준 | CPU 사용률
임계값 | 70%
임계값 근거 | API 요청은 SSR보다 부하가 고르게 분산됨. FE처럼 급격한 스파이크보다는 점진적 증가 패턴


<p>AI Pod를 늘려도 실제 추천 속도는 RunPod GPU 처리 성능에 의존. HPA는 AI Pod의 동시 요청 수용량을 확보하는 역할이며, RunPod 측 스케일링(Serverless GPU 등)도 병행 고려 필요</p>
<hr>
## Replica 수 설정

### 2.4.3 노드 여유 공간 기반 max 산정

```
Worker Node 1·2 (16 GiB, 혼합 배치 — 동일 구성):
  현재 Limit 합계: 8.0 GiB (FE 512Mi + BE 1.5Gi + AI 512Mi + Kafka 3Gi + MongoDB 2Gi + Redis 512Mi)
  K8s 시스템:      ~1.0 GiB
  합계:            ~9.0 GiB
  남는 공간:       ~7.0 GiB (Limit 기준)

  스케줄러는 Request 기준으로 배치:
    현재 Request: 2.93 GiB + 1.0 GiB (시스템) = 3.93 GiB
    남는 공간: ~12 GiB (Request 기준) → 스케줄링 여유 충분

  한 노드당 추가 가능 (Limit 기준):
    FE(512Mi) + BE(1.5Gi) + AI(512Mi) = 2.5 GiB → 충분 (4.5 GiB 잔여)
    추가로 FE 1개(512Mi) 더 가능 → 총 3.0 GiB 사용, 4.0 GiB 잔여
```

### 2.4.4 Replica 설정

| 서비스 | min | max | 근거 |
| --- | --- | --- | --- |
| **FE** | 2 | 6 | 기본 2 (podAntiAffinity로 각 노드 1). SSR Pod가 가벼워(Limit 512Mi) 노드당 2개 추가 가능 |
| **BE** | 2 | 4 | 기본 2. BE Pod Limit이 1.5Gi로 크지만 16GiB 노드에서 노드당 1개 추가 가능 |
| **AI** | 2 | 4 | 기본 2. 추천 기능 보호를 위해 노드당 1개 추가 가능. scaleIn을 늦춰 안정적 유지 |

---

**스케일링 동작 설정** 

| 항목 | FE | BE | AI | 설정 근거 |
| --- | --- | --- | --- | --- |
| **scaleOut 판단** | 30초 | 30초 | **15초** | AI는 투표 마감 후 추천 요청이 몰리므로 가장 빠르게 대응 |
| **scaleOut 단위** | **2개** | 1개 | 1개 | FE는 가벼워서 한번에 2개 추가 가능. BE/AI는 무거워서 1개씩 |
| **scaleIn 판단** | 5분 | 5분 | **10분** | AI는 추천이 간헐적으로 들어오므로 쉽게 줄이지 않음. FE/BE는 피크 후 안정화되면 감축 |
| **scaleIn 단위** | 1개 | 1개 | 1개 | 모든 서비스 1개씩 안전하게 감축 |

scaleIn을 급격하게 하면 피크가 다시 올 때 cold start(특히 Spring 부팅 ~30초)로 응답 지연 발생. 여유 있게 감축

---

### 2.4.5 **스케일링 시나리오**

**점심 피크 시나리오**

```
[11:00 평시]
  Node 1 (AZ-A): FE(1) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  Node 2 (AZ-C): FE(1) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  총: FE(2), BE(2), AI(2)

[11:30 접속 증가 → FE CPU 60% 초과]
  HPA → FE Pod 2개 추가 (한번에 2개)
  Node 1: FE(2) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  Node 2: FE(2) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  총: FE(4), BE(2), AI(2)

[11:40 접속 계속 증가 → FE CPU 여전히 60% 초과]
  HPA → FE Pod 2개 추가
  Node 1: FE(3) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  Node 2: FE(3) + BE(1) + AI(1) + MongoDB + Redis + Kafka
  총: FE(6), BE(2), AI(2)

[11:45 투표 마감 → AI CPU 60% 초과]
  HPA → AI Pod 1개 추가 (15초만에 판단)
  Node 1: FE(3) + BE(1) + AI(2) + MongoDB + Redis + Kafka
  총: FE(6), BE(2), AI(3)

[11:50 AI 부하 지속 → AI Pod 1개 추가]
  Node 2: FE(3) + BE(1) + AI(2) + MongoDB + Redis + Kafka
  총: FE(6), BE(2), AI(4)

[12:00 API 요청 증가 → BE CPU 70% 초과]
  HPA → BE Pod 1개 추가
  Node 1: FE(3) + BE(2) + AI(2) + MongoDB + Redis + Kafka
  총: FE(6), BE(3), AI(4)

[12:10 BE 부하 지속 → BE Pod 1개 추가]
  Node 2: FE(3) + BE(2) + AI(2) + MongoDB + Redis + Kafka
  총: FE(6), BE(4), AI(4)

[13:00 트래픽 감소]
  5분 후 → FE 1개씩 감축 시작
  5분 후 → BE 1개씩 감축
  10분 후 → AI 1개씩 감축 (가장 마지막)
  → 원래 상태(FE 2, BE 2, AI 2)로 복귀
```

**전제 조건**

| 항목 | 내용 |
| --- | --- |
| **metrics-server** | HPA가 CPU/메모리 사용량을 수집하기 위해 필수 설치 |
| **Request/Limit 설정** | Request/Limit이 반드시 설정되어 있어야 HPA의 % 기준 계산이 동작 |
| **노드 여유 확보** | max 도달 시 추가 Pod를 배치할 공간이 없으면 Pending 상태로 대기. 노드 리소스를 Limit 합산보다 넉넉히 확보 |

---

**HPA 전략 요약**

|  | FE | BE | AI |
| --- | --- | --- | --- |
| **역할** | SSR 렌더링 | API + DB 처리 | Kafka 수신 + RunPod 중계 |
| **중요도** | 중 | 중 | **최상** |
| **CPU 임계값** | 60% | 70% | 60% |
| **min / max** | 2 / 6 | 2 / 4 | 2 / 4 |
| **scaleOut** | 30초, 2개씩 | 30초, 1개씩 | **15초, 1개씩** |
| **scaleIn** | 5분, 1개씩 | 5분, 1개씩 | **10분, 1개씩** |

핵심 원칙: **AI > FE > BE** 순으로 보호 우선순위. AI는 가장 빠르게 증설, 가장 늦게 감축. FE는 접속 폭주 대비 한번에 많이 증설. BE는 Pod가 무거우므로 안정적으로 1개씩.
