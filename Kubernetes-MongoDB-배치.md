## **MongoDB Replica Set Kubernetes 배치 설계**

### **1. 목표**

MongoDB를 Kubernetes 환경에 **Replica Set 3멤버 구조**로 배치하여

단일 Pod 장애나 단일 노드 장애에 대해 자동 failover가 가능한 구조를 만듬

MongoDB Replica Set은 election을 통해 primary를 결정하고, primary 장애 시 secondary 중 하나가 새 primary가 된다.

복구된 기존 primary는 보통 secondary로 다시 합류

이번 설계의 주요 포인트

- MongoDB 내부 HA
    - `rs.initiate()` 이후 primary election / failover / secondary 재합류
- Kubernetes 배치 안정성
    - StatefulSet / Headless Service / PVC / anti-affinity / PDB

즉, MongoDB가 HA 동작을 담당하고, Kubernetes는 그 HA가 잘 작동할 수 있도록 스토리지, 분산 배치를 제공

StatefulSet은 stable network identity와 stable storage를 제공하고, MongoDB는 replica set으로 redundancy와 high availability를 제공

---

### **2. 왜 StatefulSet**

MongoDB는 단순 stateless 앱이 아니라, 각 pod가 서로를 이름으로 식별해야 하는 상태 저장 시스템

StatefulSet은 각 Pod에 고정된 ordinal 이름, 안정적인 네트워크 ID, 안정적인 스토리지를 제공하므로 MongoDB 같은 clustered application에 적합

따라서 Pod는 다음처럼 생성되는 구조를 사용

- `mongo-0`
- `mongo-1`
- `mongo-2`

이 이름은 Pod가 재생성되어도 유지되므로, replica set 멤버 주소를 안정적으로 구성할 수 있음

---

### **3. 목표 아키텍처**

구조

- StatefulSet 1개
    - replica 3
    - 각 Pod별 PVC 자동 생성
- **Headless Service 1개**
    - Pod별 DNS 제공
- NodePort 3개
- PodDisruptionBudget **1개**
    - voluntary disruption 시 quorum 보호
- StorageClass **1개**
    - `gp3`, `WaitForFirstConsumer`
- 수동 Replica Set 초기화
    - `rs.initiate()`

내부 통신 관점에서는 Headless Service를 통해 각 Pod가 다음 주소를 갖게 됨.

- `mongo-0.mongo-headless.prod.svc.cluster.local:27017`
- `mongo-1.mongo-headless.prod.svc.cluster.local:27017`
- `mongo-2.mongo-headless.prod.svc.cluster.local:27017`

---

### **4. AZ / 노드 배치 전략**

현재 현실적인 전제는 워커 3개, AZ 2개이긴 함

예를 들어:

- AZ-a: worker 2개
- AZ-c: worker 1개

이 경우 Pod 3개를 anti-affinity로 분산하면 보통 각 노드 1개씩 배치됨

다만 AZ 자체는 2개뿐이라 결과적으로 2개 + 1개 분포

이 구조는 노드 장애 대응에는 유효하지만, 2개 멤버가 몰린 AZ 전체 장애까지 완전하게 커버하지는 못할 수 있음

MongoDB replica set은 majority 기반으로 동작하므로, 3멤버에서 2표를 잃으면 primary 선출이 불가능해진다

결론

- 2 AZ 구성
    - 현실적이고 충분히 많이 쓰는 타협안
- 3 AZ 구성
    - 더 이상적이긴 하지만 비용, 복잡도 증가

---

### **5. 스토리지 전략**

스토리지는 gp3(EBS) 를 사용

Kubernetes에서는 이를 위해 `aws-ebs-csi-driver` 가 필요

PVC가 생성되면 EBS 볼륨 생성/attach/mount를 드라이버가 수행

StorageClass 설정

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-ebs
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
```

`WaitForFirstConsumer`

- 이 모드는 Pod가 어느 노드/AZ에 스케줄될지 결정된 뒤 그 AZ에 맞춰 볼륨을 프로비저닝하게 해줌
- 그래서 Mongo Pod가 처음 올라간 AZ에 맞게 EBS가 만들어짐
- 이후에는 그 Pod가 같은 AZ 안에서만 재배치 후보를 갖게 됨

---

### **6. Headless Service**

MongoDB는 현재 primary 하나에만 무조건 붙는 구조가 아니라

클라이언트나 replica set 멤버들이 각 멤버의 개별 주소를 알아야 함

따라서 일반 ClusterIP Service 하나만으로는 부족하고, 내부용으로 Headless Service를 둠

StatefulSet 문서도 stable network identity를 위해 Headless Service를 함께 사용하는 패턴을 설명

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-headless
  namespace: prod
spec:
  clusterIP: None
  selector:
    app: mongo
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
```

이 Service는 로드밸런서 역할이 아니라, Pod별 DNS 엔트리 제공

---

## **7. StatefulSet 예시**

아래는 self-managed MongoDB replica set을 위한 기본 StatefulSet 예시다.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo
  namespace: prod
spec:
  serviceName: mongo-headless
  replicas: 3
  podManagementPolicy: Parallel
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
    spec:
      terminationGracePeriodSeconds: 30
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: mongo
                topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: mongo
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: mongo
      containers:
        - name: mongod
          image: mongo:7.0
          command:
            - mongod
            - --bind_ip_all
            - --replSet
            - rs0
            - --dbpath
            - /data/db
          ports:
            - containerPort: 27017
              name: mongo
          volumeMounts:
            - name: mongo-data
              mountPath: /data/db
          readinessProbe:
            tcpSocket:
              port: 27017
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: 27017
            initialDelaySeconds: 30
            periodSeconds: 20
  volumeClaimTemplates:
    - metadata:
        name: mongo-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3-ebs
        resources:
          requests:
            storage: 20Gi
```

- `StatefulSet`
    - 고정 Pod identity 확보
- `podAntiAffinity`
    - 같은 노드 중복 배치 방지
    - 현재는 2 AZ / 2 Worker Node 구성이니까 required보다는 preferred
- `topologySpreadConstraints`
    - AZ / hostname 기준 최대한 분산
    - maxSkew: pod 수 차이
- `volumeClaimTemplates`
    - Pod별 독립 EBS 확보
- `whenUnsatisfiable`
    - DoNotSchedule
        - AZ 기준 topologySpreadConstraints가 적용되기 위해서는 실제로 2 AZ / 3 Worker Node여야 함.
    - ScheduleAnyway
        - 실제 구조는 2 AZ / 2 Worker Node이기 때문에 일단 배치는 해야 함
    

StatefulSet은 sticky identity와 stable storage를 제공하고, replicated stateful app 배치에 적합하다.

---

### **8. PodDisruptionBudget**

MongoDB replica set은 quorum 기반 시스템이라, 유지보수 중 한 번에 너무 많은 Pod가 내려가면 quorum이 깨질 수 있음

Kubernetes의 PDB는 voluntary disruption 시 동시에 내려갈 수 있는 Pod 수를 제한

quorum-based application에 PDB를 두는 것은 Kubernetes 공식 문서에도 직접 언급되어 있음

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: mongo-pdb
  namespace: prod
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: mongo
```

- `app: mongo` 인 Pod 3개 중
- 최소 2개는 유지되어야 함
- 따라서 drain, upgrade 같은 상황에서 동시에 2개 이상 내려가는 것을 막음

주의할 점은 PDB는 노드 강제 장애나 Pod 크래시를 막아주는 게 아니라, 자발적 pod down을 제어하는 장치라는 점

---

### **9. Replica Set 초기화**

MongoDB는 StatefulSet만 만든다고 자동으로 replica set이 활성화되지는 않음

Mongo 서버 내부에서 `mongod --replSet rs0` 로 replica set 모드로 띄운 뒤,

한 번 `rs.initiate()` 를 실행해야 함.

```jsx
kubectl exec-it mongo-0-n prod-- mongosh--eval'
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo-0.mongo-headless.prod.svc.cluster.local:27017" },
    { _id: 1, host: "mongo-1.mongo-headless.prod.svc.cluster.local:27017" },
    { _id: 2, host: "mongo-2.mongo-headless.prod.svc.cluster.local:27017" }
  ]
})
'
```

중요한 점은 이 명령을 `mongo-0` 에서 실행했다고 해서 `mongo-0` 가 영구 primary가 되는 건 아니라는 것

초기엔 `mongo-0` 가 primary가 될 가능성이 높지만, 이후 primary는 election으로 결정되며 장애 발생 시 secondary 중 하나가 primary가 됨

복구된 기존 primary는 이후에 secondary로 재합류

---

### **10. 장애 시 동작**

### **10.1 Pod 장애**

Case1: `mongo-0` 가 primary였는데 Pod가 죽음

- `mongo-1` 또는 `mongo-2` 중 하나가 election을 통해 새 primary가 됨
- `mongo-0` 가 다시 올라오면 secondary로 재합류

### **10.2 노드 장애**

노드 1대가 내려가면 그 위 Pod 1개가 사라질 수 있음

나머지 2개가 살아 있으면 majority를 만족하므로 replica set이 계속 동작할 수 있음

다만 2개 멤버가 몰린 AZ 전체가 날아가면 majority를 잃을 수 있음

### **10.3 PV / AZ 제약**

gp3(EBS)는 특정 AZ에 속하므로, 한 번 만들어진 PVC/PV는 해당 AZ 안에서만 attach 가능

따라서 Pod가 재스케줄될 때는 같은 AZ의 노드만 후보가 됨

이 제약은 StatefulSet + EBS 조합에서 반드시 고려해야 하는 부분

이 점 때문에 `WaitForFirstConsumer` 설정이 중요

---

### **11. 애플리케이션 접속 방식**

애플리케이션은 단일 host가 아니라 replica set URI 로 접속해야 failover를 따라갈 수 있음

MongoDB replication 문서와 replica set 개념상, 클라이언트는 전체 replica set topology를 알고 primary 변화를 추적할 수 있어야 한다.

예시:

```bash
mongodb://mongo-0.mongo-headless.prod.svc.cluster.local:27017,mongo-1.mongo-headless.prod.svc.cluster.local:27017,mongo-2.mongo-headless.prod.svc.cluster.local:27017/?replicaSet=rs0
```

이렇게 해야 primary 변경 시 드라이버가 새 primary를 인식할 수 있다.

---

### **12. 외부 서비스 접근 구조**

운영 내부 통신은 Headless Service로 충분하지만 프로젝트 구성에서 runpod같은 외부 서비스에서MongoDB 연결이 필요하기 때문에 별도 외부 노출 경로가 필요

V2 아키텍처에서 사용한 방법인 수동 NLB와 NodePort Service 구조를 통해 해결

중요한 점은 NodePort를 특정 Service가 아닌 개별 pod에 대해 열어야 하는 것

즉 내부용과 외부용을 분리

- 내부용
    - `mongo-headless`
    - 내부 BE가 `mongo-0...`, `mongo-1...`, `mongo-2...` 로 seed list 구성
- 외부용
    - Pod 전체를 한 Service로 묶는 NodePort 하나가 아니라
    - Pod별 외부 endpoint 가 필요
    - `mongo-0-external` → NodePort 32017
    - `mongo-1-external` → NodePort 32018
    - `mongo-2-external` → NodePort 32019
    - NLB
        - `:27017` → worker nodes `:32017` → `mongo-0`
        - `:27018` → worker nodes `:32018` → `mongo-1`
        - `:27019` → worker nodes `:32019` → `mongo-2`

이런식으로 구성하면 외부 서비스도 이전 내부에서 MongoDB를 호출하듯이 호출 가능

```bash
mongodb://nlb.example.com:27017,nlb.example.com:27018,nlb.example.com:27019/?replicaSet=rs0
```

예시:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-0-external
  namespace: prod
spec:
  type: NodePort
  selector:
    statefulset.kubernetes.io/pod-name: mongo-0
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
      nodePort: 32017
```

---

### **13. Operator**

현재 설계는 Operator 없이도 가능한 self-managed 방식

실제로 StatefulSet + Headless Service + PVC + `rs.initiate()` 만으로도 replica set 기본 구성은 가능

다만 Operator는 Kubernetes의 Operator pattern 을 MongoDB에 적용한 형태로, MongoDB 전용 CRD/Controller를 제공해 배포, 스케일, 업그레이드, 재구성을 더 선언적으로 관리하게 해줌

Kubernetes의 Operator pattern은 custom resources와 custom controllers를 조합해 운영 지식을 자동화하는 방식이고, MongoDB는 Kubernetes Operator를 제공한다.

즉

- POC / 학습 / 소규모: self-managed
- 운영 / 업그레이드 / 장기 관리: Operator 검토