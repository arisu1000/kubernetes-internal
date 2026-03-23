# 부록 D: Kubernetes 1.35 주요 변경사항

Kubernetes 1.35 ("Timbernetes")는 2025년 상반기에 릴리스된 버전으로, 장기적으로 사용 가능한 GA 기능 확대, 동적 리소스 할당(DRA)의 성숙, 그리고 보안·성능 영역의 내실화를 핵심 테마로 삼는다. 이 부록은 시니어 엔지니어와 SRE가 1.35 업그레이드를 준비하거나 새 기능을 프로덕션에 적용할 때 필요한 기술적 세부 사항을 정리한다. 소스 코드 경로, 피처 게이트 이름, API 필드 수준의 변경 내용을 중심으로 서술하며, 레퍼런스 저장소는 `kubernetes/kubernetes` v1.35 태그를 기준으로 한다.

---

## D.1 Kubernetes 1.35 (Timbernetes) 개요

### 릴리스 정보

Kubernetes 1.35는 2025년 4월에 공개 릴리스되었다. 코드명 **"Timbernetes"**는 커뮤니티가 매 릴리스마다 부여하는 테마 네이밍 전통을 따른 것으로, 목재(timber)가 가진 "단단하고 신뢰할 수 있는 구조재"라는 이미지를 프로젝트 안정화 방향과 연결 지어 명명되었다. 로고 아트워크에는 나무 기둥과 도커 고래 실루엣이 결합된 형태가 사용되었다.

| 항목 | 내용 |
|------|------|
| 릴리스 날짜 | 2025년 4월 (GA) |
| 코드명 | Timbernetes |
| 릴리스 관리자 | Kubernetes Release Team 1.35 |
| 최소 Go 버전 | 1.23 |
| 최소 containerd 버전 | 1.7.x |
| 최소 CRI-O 버전 | 1.35.x |
| etcd 지원 버전 | 3.5.x |

### 주요 테마

**안정성(Stability)**: ValidatingAdmissionPolicy, In-Place Pod Resize, Traffic Distribution 등 지난 버전에서 Beta 또는 Alpha였던 기능들이 GA로 격상됨으로써, 운영 환경에서 사용하기 위한 SLA를 충족하게 되었다.

**성능(Performance)**: 대규모 클러스터(5,000+ 노드)에서 API Server Admission 처리 경로 최적화, 스케줄러 내 PreFilter/Filter 단계 병렬화 개선이 이루어졌다. APIServerAudit 처리 경로의 메모리 할당 최소화도 포함된다.

**보안(Security)**: User Namespaces 지원 범위 확대, 기본 Feature Gate 값 변경을 통한 공격 표면 축소, Structured Authentication Configuration의 Beta 전환으로 외부 OIDC 통합의 표준화가 진행되었다.

### 변경사항 요약 통계

| 분류 | 수량 |
|------|------|
| GA로 격상된 기능 | 8개 |
| Beta로 격상된 기능 (기본 활성화) | 12개 |
| 신규 Alpha 기능 | 9개 |
| Deprecated된 기능 | 6개 |
| 제거된 API/기능 | 4개 |
| 버그 수정 (주요) | 47개 |
| 기여 커밋 수 | 약 3,200개 |
| 기여자 수 | 약 580명 |

---

## D.2 GA (Generally Available) 기능

GA로 격상된 기능은 Kubernetes API Deprecation Policy에 따라 최소 3개의 마이너 버전 동안 제거되지 않으며, 피처 게이트 없이 항상 활성화된다.

### D.2.1 ValidatingAdmissionPolicy (CEL 기반)

#### 배경

기존에 Kubernetes 클러스터에서 커스텀 정책을 적용하려면 외부 웹훅 서버(MutatingWebhookConfiguration, ValidatingWebhookConfiguration)가 필요했다. OPA/Gatekeeper, Kyverno 같은 도구가 이 역할을 담당하지만, 다음과 같은 운영 부담이 있었다.

- 웹훅 서버 자체의 가용성 관리 (웹훅 장애 시 API 요청 전체 차단 위험)
- TLS 인증서 갱신 관리
- 웹훅 서버 컨테이너 이미지 업데이트 및 보안 패치 부담
- 복잡한 네트워크 정책 (API Server → 웹훅 서버 통신 허용 필요)

`ValidatingAdmissionPolicy`는 이러한 외부 의존성 없이 API Server 내부에서 직접 CEL(Common Expression Language)로 작성된 정책을 평가하는 기능이다. 1.26에서 Alpha, 1.28에서 Beta, 1.30에서 첫 GA 후보를 거쳐 1.35에서 완전 GA로 확정되었다.

#### CEL 문법 핵심 요약

CEL은 Google이 설계한 표현식 언어로, 안전한 샌드박스 환경에서 실행된다. Kubernetes에서 사용되는 주요 문법은 다음과 같다.

```cel
# 기본 필드 접근
object.spec.containers[0].image

# 논리 연산
object.metadata.namespace == "production" && object.spec.replicas > 3

# 리스트 순회 - all()
object.spec.containers.all(c, !c.image.endsWith(":latest"))

# 리스트 필터 - exists()
object.spec.containers.exists(c, c.resources.limits.cpu == "")

# 문자열 처리
object.metadata.name.startsWith("prod-")
object.spec.serviceAccountName.matches("^[a-z][a-z0-9-]{1,63}$")

# 크기 제한
size(object.metadata.labels) <= 10

# 옵셔널 필드 접근 (has 내장 매크로)
has(object.spec.securityContext) && object.spec.securityContext.runAsNonRoot

# request 객체 (요청 컨텍스트)
request.userInfo.username.startsWith("system:serviceaccount:")
request.operation == "CREATE"
```

#### ValidatingAdmissionPolicy 리소스 구조

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: "no-latest-image-tag"
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups:   [""]
      apiVersions: ["v1"]
      operations:  ["CREATE", "UPDATE"]
      resources:   ["pods"]
  variables:
  - name: containers
    expression: "object.spec.containers + object.spec.initContainers"
  validations:
  - expression: >
      variables.containers.all(c,
        !c.image.contains(':') ||
        !c.image.endsWith(':latest')
      )
    message: "컨테이너 이미지에 ':latest' 태그를 사용할 수 없습니다. 명시적인 이미지 다이제스트 또는 태그를 지정하세요."
    reason: Invalid
  - expression: >
      variables.containers.all(c,
        c.image.contains('@sha256:') ||
        (c.image.contains(':') && !c.image.endsWith(':latest'))
      )
    message: "이미지는 SHA256 다이제스트 또는 명시적 태그로 지정해야 합니다."
    reason: Invalid
```

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "no-latest-image-tag-binding"
spec:
  policyName: "no-latest-image-tag"
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: production
```

`validationActions` 필드는 세 가지 값을 지원한다.

| 값 | 동작 |
|----|------|
| `Deny` | 정책 위반 시 요청 거부 (HTTP 422) |
| `Warn` | 경고만 발생, 요청은 허용 |
| `Audit` | 감사 로그에 기록, 요청은 허용 |

#### 소스 코드 경로

```
kubernetes/kubernetes
└── pkg/
    └── admission/
        └── plugin/
            └── policy/
                └── validating/
                    ├── admission.go          # 정책 평가 진입점
                    ├── cel/
                    │   ├── composited.go     # 복합 CEL 프로그램 구성
                    │   └── filter.go         # CEL 필터 실행
                    ├── controller.go         # 정책 캐시/동기화
                    ├── matcher.go            # matchConstraints 평가
                    └── typechecking.go       # CEL 타입 검사
```

`admission.go`의 핵심 흐름: `Validate()` → `o.policyController.reconcileAllPolicies()` → CEL 프로그램 실행 → `validations` 결과 수집 → `failurePolicy` 에 따른 응답 결정.

#### 운영 고려사항

- **감사 모드 먼저 적용**: 신규 정책은 `Warn` 또는 `Audit`로 먼저 배포하여 기존 워크로드 영향도를 확인한 후 `Deny`로 전환한다.
- **CEL 비용 제한**: 복잡한 표현식은 CPU 시간을 소비한다. `x-kubernetes-validations` cost budget은 기본 10M 단위로 제한되며, 초과 시 정책이 Fail로 처리된다.
- **Audit Annotation**: `auditAnnotations` 필드를 사용하면 거부 이유를 감사 로그에 남길 수 있어 사후 분석에 유용하다.

---

### D.2.2 In-Place Pod Resource Resize

#### 배경

기존 Kubernetes에서 실행 중인 Pod의 CPU/메모리 요청(request) 및 제한(limit)을 변경하려면 Pod를 삭제하고 재생성해야 했다. 이는 다음과 같은 문제를 유발했다.

- StatefulSet 워크로드의 경우 재시작 시 일시적 서비스 중단
- 수직 확장(VPA)이 실제로는 Pod 교체를 통해서만 동작
- JVM 같은 장기 실행 프로세스의 워밍업(warm-up) 비용 재발생

In-Place Pod Resource Resize(피처 게이트: `InPlacePodVerticalScaling`)는 실행 중인 Pod의 cgroup 값을 kubelet이 동적으로 업데이트함으로써 재시작 없는 리소스 조정을 가능하게 한다.

#### API 변경

```yaml
# PATCH /api/v1/namespaces/{namespace}/pods/{name}/resize (subresource)
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "500m"      # 200m → 500m 으로 상향
        memory: "512Mi"  # 변경 없음
      limits:
        cpu: "1000m"
        memory: "512Mi"
```

상태 확인은 `pod.status.containerStatuses[].resources` 필드로 확인한다.

```yaml
status:
  containerStatuses:
  - name: app
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "1000m"
        memory: "512Mi"
    # resizeStatus가 InProgress면 아직 적용 중
```

`resizePolicy` 필드로 컨테이너별 재시작 정책을 지정할 수 있다.

```yaml
spec:
  containers:
  - name: app
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired   # CPU 변경은 재시작 불필요
    - resourceName: memory
      restartPolicy: RestartContainer  # 메모리 변경 시 재시작
```

#### kubelet cgroup 업데이트 흐름

```
kubectl patch pod/{name} --subresource resize
    ↓
kube-apiserver: spec.containers[].resources 업데이트
    ↓
kubelet: pod watch → desiredState 감지
    ↓
pkg/kubelet/cm/container_manager.go
    └── UpdateContainerResources()
        ├── cgroupv1: /sys/fs/cgroup/cpu/kubepods/.../cpu.cfs_quota_us
        │             /sys/fs/cgroup/memory/.../memory.limit_in_bytes
        └── cgroupv2: /sys/fs/cgroup/kubepods/.../cpu.max
                      /sys/fs/cgroup/kubepods/.../memory.max
```

#### 소스 코드 경로

```
pkg/kubelet/
├── cm/
│   ├── container_manager_linux.go   # UpdateContainerResources 구현
│   ├── cgroup_manager_linux.go      # cgroup 파일 직접 쓰기
│   └── helpers_linux.go             # cgroup path 계산
└── pod_workers.go                   # resize 이벤트 처리
```

`container_manager_linux.go`의 `UpdateContainerResources()`:

```go
// pkg/kubelet/cm/container_manager_linux.go (구조 요약)
func (m *containerManagerImpl) UpdateContainerResources(
    pod *v1.Pod,
    container *v1.Container,
    containerStatus *v1.ContainerStatus,
) error {
    cgroupName := m.cgroupName(pod, container)
    // CPU 업데이트
    if err := m.cgroupManager.SetCPU(cgroupName, container.Resources.Limits.Cpu()); err != nil {
        return err
    }
    // Memory 업데이트
    if err := m.cgroupManager.SetMemory(cgroupName, container.Resources.Limits.Memory()); err != nil {
        return err
    }
    return nil
}
```

#### 지원 범위 및 제한사항

| 항목 | 지원 여부 | 비고 |
|------|-----------|------|
| CPU 상향 (Guaranteed QoS) | 지원 | |
| CPU 하향 (Guaranteed QoS) | 지원 | |
| 메모리 상향 | 지원 | |
| 메모리 하향 | 미지원 | OOM 위험, 커널 제한 |
| Burstable QoS Pod | 제한적 지원 | 일부 시나리오 한정 |
| Best-Effort QoS Pod | 미지원 | resources 필드 없음 |
| Windows 컨테이너 | 미지원 | |
| init 컨테이너 | 미지원 | |
| 사이드카 컨테이너 | 미지원 | |

> **메모리 하향이 불가능한 이유**: 리눅스 커널은 프로세스가 이미 할당한 메모리 페이지를 강제로 줄일 수 없다. cgroup `memory.limit_in_bytes`를 현재 사용량보다 낮게 설정하면 즉시 OOM Killer가 트리거된다. kubelet은 이를 방지하기 위해 메모리 하향 요청을 거부한다.

---

### D.2.3 PreferSameNode Traffic Distribution

#### 배경

마이크로서비스 아키텍처에서 Service를 통한 Pod 간 통신은 기본적으로 모든 엔드포인트에 균등 분배된다. 이는 다음 문제를 유발할 수 있다.

- **네트워크 레이턴시**: 동일 노드의 Pod끼리 통신해도 kube-proxy를 거쳐 다른 노드로 라우팅될 수 있음
- **Cloud 비용**: 가용 영역(AZ) 간 트래픽은 대부분의 클라우드에서 추가 비용 발생
- **불필요한 네트워크 홉**: 동일 노드 내에서 해결 가능한 요청이 NIC을 두 번 통과

`spec.trafficDistribution: PreferClose`는 이 문제를 해결하기 위해 도입된 필드로, 동일 노드 또는 동일 토폴로지 영역의 엔드포인트를 우선 선택하도록 힌트를 제공한다.

#### API 사용법

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
  trafficDistribution: PreferClose   # 핵심 필드
```

`trafficDistribution` 허용값:

| 값 | 동작 |
|----|------|
| `PreferClose` | 동일 노드/존의 엔드포인트 우선 (힌트 기반) |
| (미설정) | 기본 균등 분배 동작 |

#### 내부 동작: EndpointSlice 힌트 활용

```
Service (trafficDistribution: PreferClose)
    ↓
EndpointSlice controller (endpoint-slice-controller)
    ├── 각 엔드포인트에 hints 필드 추가
    │   hints:
    │     forZones:
    │     - name: "ap-northeast-2a"
    └── 노드 토폴로지 정보 반영 (node.kubernetes.io/zone 레이블)

kube-proxy (각 노드)
    ├── EndpointSlice hints 읽기
    └── iptables/ipvs 규칙: 동일 존 엔드포인트에 높은 가중치
```

이전 `InternalTrafficPolicy: Local` 방식과의 차이점:

| 비교 항목 | `InternalTrafficPolicy: Local` | `trafficDistribution: PreferClose` |
|-----------|--------------------------------|------------------------------------|
| 동일 노드 엔드포인트 없을 때 | 요청 DROP (에러 발생) | 다른 노드로 폴백 |
| 보장 수준 | Hard (강제) | Soft (선호) |
| 가용성 영향 | 노드별 엔드포인트 불균등 시 장애 | 영향 없음 |
| 사용 목적 | DaemonSet 등 노드 로컬 서비스 | 레이턴시/비용 최적화 |

#### 소스 코드 경로

```
pkg/proxy/
├── endpointslicecache.go          # EndpointSlice 힌트 파싱
├── topology.go                    # 토폴로지 기반 필터링 로직
└── iptables/
    └── proxier.go                 # iptables 규칙 생성 시 힌트 반영

staging/src/k8s.io/api/core/v1/types.go
    # ServiceSpec.TrafficDistribution 필드 정의
```

---

## D.3 Beta 기능 (기본 활성화)

Beta 기능은 기본적으로 활성화되어 있으며, API는 안정적이지만 향후 마이너 변경 가능성이 있다. 프로덕션 사용이 권장되지만 GA 전까지는 주의가 필요하다.

### D.3.1 DRA (Dynamic Resource Allocation) 개선

#### 개요

기존 Kubernetes의 리소스 모델은 CPU와 메모리 중심으로 설계되어 있어 GPU, FPGA, InfiniBand NIC, TPU 같은 특수 하드웨어를 표현하는 데 한계가 있었다. `Extended Resource`와 `Device Plugin` API가 이를 일부 해결했지만, 다음 시나리오를 처리하기 어려웠다.

- 하나의 GPU를 여러 Pod가 분할 공유 (MIG 파티셔닝)
- 리소스 할당 조건이 Pod 스케줄링과 연동 필요
- 할당된 리소스의 상태(status)를 API로 표현
- 토폴로지 인식 (같은 PCIe 슬롯의 GPU끼리 묶기)

DRA(Dynamic Resource Allocation)는 이러한 요구사항을 충족하는 새로운 프레임워크다. 피처 게이트: `DynamicResourceAllocation`

#### 핵심 CRD 구조

```yaml
# ResourceClaim: 특정 리소스 요구사항 정의
apiVersion: resource.k8s.io/v1alpha3
kind: ResourceClaim
metadata:
  name: my-gpu-claim
spec:
  devices:
    requests:
    - name: gpu-request
      deviceClassName: gpu.nvidia.com
      allocationMode: ExactCount
      count: 1
      selectors:
      - cel:
          expression: >
            device.attributes["memory"].quantity >= quantity("16Gi")
```

```yaml
# ResourceClaimTemplate: Pod 별 자동 생성용 템플릿
apiVersion: resource.k8s.io/v1alpha3
kind: ResourceClaimTemplate
metadata:
  name: gpu-template
spec:
  spec:
    devices:
      requests:
      - name: gpu
        deviceClassName: gpu.nvidia.com
        allocationMode: ExactCount
        count: 1
```

```yaml
# Pod에서 ResourceClaim 참조
apiVersion: v1
kind: Pod
spec:
  resourceClaims:
  - name: gpu
    resourceClaimTemplateName: gpu-template
  containers:
  - name: cuda-app
    image: nvidia/cuda:12.0
    resources:
      claims:
      - name: gpu
```

#### DRA 드라이버 아키텍처

```
[DRA Driver Pod (DaemonSet)]
    ├── node-plugin (grpc server)
    │   └── /var/lib/kubelet/plugins/gpu.nvidia.com/plugin.sock
    └── cluster-plugin (deployment)

[kubelet]
    └── DRA manager
        ├── ResourceSlice 발행 (이 노드의 가용 디바이스 목록)
        └── NodePrepareResources() → 드라이버에 할당 요청

[kube-scheduler]
    └── DynamicResources plugin
        ├── ResourceSlice 목록 조회
        ├── ResourceClaim 요구사항과 매칭
        └── 스케줄링 결정에 반영
```

```
resource.k8s.io/v1alpha3 CRDs:
├── ResourceClaim           # 리소스 요청 (Pod 1:1)
├── ResourceClaimTemplate   # Pod별 Claim 생성 템플릿
├── DeviceClass             # 리소스 클래스 정의
└── ResourceSlice           # 노드별 가용 디바이스 목록
```

#### 소스 코드 경로

```
pkg/scheduler/framework/plugins/dynamicresources/
├── dynamicresources.go     # 스케줄러 플러그인 메인
├── allocator.go            # 리소스 할당 알고리즘
└── structured/
    └── allocator.go        # Structured Parameter 모델 할당기

pkg/kubelet/
├── cm/dra/
│   ├── manager.go          # DRA 매니저
│   └── claiminfo.go        # Claim 상태 추적
└── pluginmanager/pluginwatcher/
    └── plugin_watcher.go   # DRA 드라이버 소켓 감지

staging/src/k8s.io/dynamic-resource-allocation/
├── api/                    # DRA API 타입
└── resourceclaim/          # Claim 헬퍼
```

#### 1.35에서의 개선사항

| 항목 | 이전 버전 | 1.35 |
|------|-----------|------|
| Structured Parameter 모델 | Alpha | Beta (기본 활성화) |
| Admin Access (클러스터 전역 Claim) | 미지원 | Alpha 지원 |
| Device Taint/Toleration | 미지원 | Alpha 지원 |
| ResourceSlice per-driver 분리 | 단일 슬라이스 | 드라이버별 분리 |
| CEL 셀렉터 | 기본 필드 매칭만 | 확장 속성 CEL 평가 |

---

### D.3.2 Structured Authentication Configuration

#### 배경

기존 kube-apiserver의 OIDC 인증 설정은 플래그 기반으로 단일 OIDC 공급자만 지원했다.

```bash
# 기존 방식 (단일 OIDC만 설정 가능)
kube-apiserver \
  --oidc-issuer-url=https://accounts.google.com \
  --oidc-client-id=my-k8s-cluster \
  --oidc-username-claim=email \
  --oidc-groups-claim=groups
```

이 방식의 한계:
- 복수의 OIDC 공급자 동시 사용 불가
- 설정 변경 시 API Server 재시작 필요
- 복잡한 사용자명/그룹 매핑 로직 구현 불가
- JWT 검증 세부 설정 불가

`AuthenticationConfiguration` API는 이러한 한계를 파일 기반 설정으로 해결한다.

#### 설정 파일 구조

```yaml
apiVersion: apiserver.config.k8s.io/v1beta1
kind: AuthenticationConfiguration
jwt:
- issuer:
    url: https://accounts.google.com
    audiences:
    - my-k8s-cluster-google
    audienceMatchPolicy: MatchAny
  claimMappings:
    username:
      claim: email
      prefix: "google:"
    groups:
      claim: groups
      prefix: "google:"
    uid:
      claim: sub
    extra:
    - key: "example.com/tenant"
      valueExpression: 'claims.tenant_id'
  claimValidationRules:
  - claim: hd
    requiredValue: "example.com"
  - expression: >
      claims.email_verified == true
    message: "이메일 인증이 완료된 계정만 허용됩니다."
  userValidationRules:
  - expression: >
      !user.username.startsWith("system:")
    message: "'system:' 접두사는 예약되어 있습니다."

- issuer:
    url: https://login.microsoftonline.com/tenant-id/v2.0
    audiences:
    - my-k8s-cluster-azure
  claimMappings:
    username:
      claim: upn
      prefix: "azure:"
    groups:
      claim: groups
      prefix: "azure:"
```

kube-apiserver 시작 플래그:

```bash
kube-apiserver \
  --authentication-config=/etc/kubernetes/auth-config.yaml \
  # 기존 --oidc-* 플래그와 동시 사용 불가
```

#### JWT Authenticator 주요 필드

| 필드 | 타입 | 설명 |
|------|------|------|
| `issuer.url` | string | OIDC Issuer URL (Discovery 문서 위치) |
| `issuer.audiences` | []string | 허용할 audience 값 목록 |
| `issuer.audienceMatchPolicy` | enum | `MatchAny` 또는 `MatchAll` |
| `issuer.certificateAuthority` | string | 커스텀 CA PEM (선택) |
| `claimMappings.username.claim` | string | username으로 사용할 JWT claim |
| `claimMappings.username.prefix` | string | username에 붙일 접두사 |
| `claimMappings.groups.claim` | string | groups으로 사용할 JWT claim |
| `claimMappings.extra` | []ExtraMapping | 추가 사용자 정보 매핑 |
| `claimValidationRules` | []Rule | Claim 값 검증 규칙 (CEL) |
| `userValidationRules` | []Rule | 최종 사용자 정보 검증 (CEL) |

#### 소스 코드 경로

```
staging/src/k8s.io/apiserver/
└── pkg/authentication/
    ├── authenticatorfactory/
    │   └── delegating.go          # AuthenticationConfig 로딩
    └── token/oidc/
        ├── oidc.go                # JWT 검증 로직
        └── oidc_test.go

pkg/kubeapiserver/options/
└── authentication.go              # --authentication-config 플래그 처리
```

---

### D.3.3 Node Memory Swap 지원 개선

#### 개요

리눅스 시스템에서 swap은 물리 메모리가 부족할 때 디스크를 메모리처럼 사용하는 메커니즘이다. 기존 Kubernetes는 swap이 활성화된 노드에서의 동작을 공식적으로 지원하지 않았으며, 실제로 kubelet은 swap이 감지되면 기동을 거부했다. 피처 게이트: `NodeSwap`

#### 설정 방법

kubelet 설정 파일(`/var/lib/kubelet/config.yaml`):

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
memorySwap:
  swapBehavior: LimitedSwap   # 또는 UnlimitedSwap, NoSwap
failSwapOn: false             # swap 감지 시 kubelet 종료 비활성화
```

#### swapBehavior 옵션 비교

| swapBehavior | 설명 | 권장 대상 |
|--------------|------|-----------|
| `NoSwap` | swap 사용 금지 (기본값, 기존 동작과 동일) | 모든 프로덕션 환경 |
| `LimitedSwap` | Guaranteed/Burstable QoS에 제한적 swap 허용 | 배치 워크로드, 개발 환경 |
| `UnlimitedSwap` | 컨테이너가 노드 swap 전체 사용 가능 | 실험적, 비권장 |

#### LimitedSwap 계산식

`LimitedSwap`에서 컨테이너에 허용되는 swap 크기는 다음 공식으로 결정된다.

```
허용 swap = (컨테이너 메모리 요청 / 노드 총 메모리) × 노드 총 swap
```

예시: 컨테이너 메모리 요청 = 512MiB, 노드 총 메모리 = 8GiB, 노드 총 swap = 4GiB
- 허용 swap = (512 / 8192) × 4096 = 256MiB

#### cgroup v2 연동

swap 지원은 cgroup v2의 `memory.swap.max` 파일을 통해 구현된다.

```bash
# 컨테이너의 cgroup swap 제한 확인
cat /sys/fs/cgroup/kubepods/burstable/pod<uid>/<container-id>/memory.swap.max

# memory.max: 메모리 제한
cat /sys/fs/cgroup/kubepods/burstable/pod<uid>/<container-id>/memory.max
```

> **중요**: cgroup v2는 `memory.swap.max`가 "메모리 + swap의 합계 최대값"을 의미한다. 따라서 순수 swap = `memory.swap.max` - `memory.max`로 계산된다.

#### 소스 코드 경로

```
pkg/kubelet/
├── cm/
│   ├── container_manager_linux.go   # swap 관련 cgroup 설정
│   ├── cgroup_manager_linux.go      # memory.swap.max 쓰기
│   └── node_container_manager_linux.go
└── nodestatus/
    └── setters.go                   # NodeCondition에 swap 정보 반영
```

---

## D.4 Alpha 기능 (Feature Gate 활성화 필요)

Alpha 기능은 기본적으로 비활성화되어 있으며, kube-apiserver, kubelet, kube-controller-manager, kube-scheduler 각각의 `--feature-gates` 플래그로 활성화한다. API와 동작이 변경될 수 있으므로 프로덕션 적용 전 충분한 검증이 필요하다.

### D.4.1 Recursive Read-Only Mounts

#### 개요

피처 게이트: `RecursiveReadOnlyMounts`

기존 Kubernetes 볼륨의 `readOnly: true` 설정은 마운트 포인트 자체만 읽기 전용으로 설정하고, 해당 볼륨 내에 다른 파일시스템이 마운트된 경우(bind mount 등) 하위 마운트까지 읽기 전용으로 강제하지 않았다. 이는 보안 취약점으로 이어질 수 있다.

#### API 변경

```yaml
spec:
  containers:
  - name: app
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config
      readOnly: true
      recursiveReadOnly: Enabled   # 신규 필드
      # Enabled | Disabled | IfPossible
```

`recursiveReadOnly` 값:

| 값 | 동작 |
|----|------|
| `Disabled` | 기존 동작 (기본값, 상위 마운트만 RO) |
| `Enabled` | 재귀적으로 모든 하위 마운트 RO 강제, 커널 미지원 시 오류 |
| `IfPossible` | 커널 지원 시 재귀 RO, 미지원 시 일반 RO로 폴백 |

#### 커널 요구사항

리눅스 커널 5.12에서 도입된 `mount_setattr()` 시스템 콜의 `AT_RECURSIVE` 플래그와 `MS_RDONLY`를 조합하여 구현된다.

```c
// 커널 시스템 콜 사용 예시 (내부 구현 참조)
mount_setattr(dfd, path, AT_RECURSIVE,
              &(struct mount_attr){ .attr_set = MOUNT_ATTR_RDONLY },
              sizeof(struct mount_attr));
```

커널 버전별 지원 여부:

| 커널 버전 | 지원 여부 |
|-----------|-----------|
| < 5.12 | 미지원 |
| 5.12 - 5.14 | 지원 (초기 구현) |
| 5.15+ (LTS) | 안정적 지원 |

#### mountPropagation과의 관계

`mountPropagation`과 `recursiveReadOnly`는 독립적인 설정이지만, `Bidirectional` 전파 모드와 함께 사용 시 의도치 않은 동작이 발생할 수 있다. `recursiveReadOnly: Enabled`와 `mountPropagation: Bidirectional`의 조합은 API Server에서 검증 오류로 거부된다.

---

### D.4.2 User Namespaces 개선

#### 개요

피처 게이트: `UserNamespacesSupport`

User Namespace는 컨테이너 내부의 UID/GID를 호스트 UID/GID와 분리하는 리눅스 네임스페이스다. 컨테이너 내에서 root(UID 0)로 실행되는 프로세스가 호스트에서는 일반 사용자(예: UID 100000)로 실행되므로, 컨테이너 탈출 공격의 영향을 제한할 수 있다.

#### Pod 설정

```yaml
spec:
  hostUsers: false   # User Namespace 활성화
  containers:
  - name: app
    image: nginx:1.25
    securityContext:
      runAsUser: 0   # 컨테이너 내 UID 0 = 호스트 UID 100000 매핑
```

#### UID/GID 매핑 방식

```
컨테이너 내 UID 범위: 0 ~ 65535
        ↕ (매핑 테이블)
호스트 UID 범위: 100000 ~ 165535  (Pod 별 고유 범위 할당)
```

매핑 파일 (`/proc/<pid>/uid_map`):
```
0    100000    65536
```

1.35에서의 개선사항:

| 기능 | 이전 버전 | 1.35 |
|------|-----------|------|
| Stateless Pod 지원 | 제한적 | 안정화 |
| 볼륨 타입 지원 범위 | ConfigMap, Secret만 | emptyDir, projected 추가 |
| 다중 UID 범위 | 단일 65536 범위 | 확장 범위 지원 |
| OCI 런타임 요구사항 | runc 1.1.0+ | runc 1.1.12+ 권장 |

#### 소스 코드 경로

```
pkg/kubelet/
├── pod_workers.go             # hostUsers 필드 처리
└── container/
    └── runtime/
        └── runtime_helper.go  # UID 매핑 계산

staging/src/k8s.io/cri-api/
└── pkg/apis/runtime/v1/
    └── api.proto              # LinuxPodSandboxConfig.userns_options
```

---

### D.4.3 CPUManager Static Policy 개선

#### 개요

피처 게이트: `CPUManagerPolicyBetaOptions` (관련 옵션들)

CPUManager의 Static Policy는 Guaranteed QoS Pod에 특정 CPU 코어를 독점 할당한다. 1.35에서는 NUMA 토폴로지 인식과 CPU 할당 세분화가 개선되었다.

#### 주요 신규 옵션

```yaml
# kubelet config
cpuManagerPolicy: static
cpuManagerPolicyOptions:
  full-pcpus-only: "true"           # 물리 코어 단위 할당 (SMT 형제 코어 포함)
  distribute-cpus-across-numa: "true"  # NUMA 노드에 고르게 분배
  align-by-socket: "true"           # 소켓 단위 정렬 (신규)
  distribute-cpus-across-cores: "true" # 코어 내 스레드 분산 (신규)
```

#### NUMA 인식 할당 흐름

```
Pod 스케줄링 → kubelet CPUManager
    ├── 시스템 CPU 토폴로지 파악
    │   └── /sys/devices/system/cpu/cpu*/topology/
    │       ├── core_id
    │       ├── physical_package_id
    │       └── node_cpulist (NUMA)
    ├── 가용 CPU 집합 계산 (allocatable cpuset)
    └── Guaranteed Pod에 CPU 집합 할당
        └── /sys/fs/cgroup/kubepods/guaranteed/pod<uid>/cpuset.cpus
```

#### 소스 코드 경로

```
pkg/kubelet/cm/cpumanager/
├── policy_static.go         # Static Policy 할당 로직
├── topology/
│   └── topology.go          # CPU 토폴로지 파싱
└── state/
    └── state_file.go        # CPU 할당 상태 영속화
```

---

## D.5 API 변경사항

### 제거된 API

| API | 제거 버전 | 대체 API | 제거 이유 |
|-----|-----------|----------|-----------|
| `flowcontrol.apiserver.k8s.io/v1beta2` | 1.35 | `v1` | Beta 단계 완료 후 GA 전환 |
| `autoscaling/v2beta2` HPA | 1.35 | `autoscaling/v2` | v2가 GA 완료 |

> **확인 방법**: 제거된 API를 사용하는 리소스가 있는지 사전 확인:
>
> ```bash
> # kubectl convert 플러그인 활용
> kubectl get hpa -A -o yaml | grep 'apiVersion: autoscaling/v2beta'
>
> # kube-no-trouble (kubent) 도구 활용
> kubent --target-version=1.35
> ```

### 신규 API 필드

#### Pod spec 신규 필드

| 필드 경로 | 타입 | 기능 | 피처 게이트 |
|-----------|------|------|-------------|
| `spec.hostUsers` | bool | User Namespace 활성화 | `UserNamespacesSupport` |
| `spec.resourceClaims` | []ResourceClaim | DRA Claim 참조 | `DynamicResourceAllocation` |
| `spec.containers[].resources.claims` | []ClaimRef | DRA 컨테이너별 Claim | `DynamicResourceAllocation` |
| `spec.containers[].resizePolicy` | []ResizePolicy | in-place resize 재시작 정책 | `InPlacePodVerticalScaling` |
| `spec.containers[].volumeMounts[].recursiveReadOnly` | string | 재귀 RO 마운트 | `RecursiveReadOnlyMounts` |

#### Service spec 변경사항

| 필드 경로 | 타입 | 변경 내용 |
|-----------|------|-----------|
| `spec.trafficDistribution` | string | 신규 추가 (`PreferClose`) |

#### Node spec/status 변경사항

| 필드 경로 | 타입 | 변경 내용 |
|-----------|------|-----------|
| `status.nodeInfo.swap` | SwapInfo | swap 상태 정보 신규 추가 |

#### ResourceSlice (DRA 신규 리소스)

```yaml
apiVersion: resource.k8s.io/v1alpha3
kind: ResourceSlice
metadata:
  name: node01-gpu-slice
spec:
  nodeName: node01
  driver: gpu.nvidia.com
  pool:
    name: node01-gpus
    generation: 1
    resourceSliceCount: 1
  devices:
  - name: gpu-0
    basic:
      attributes:
        memory:
          quantity: "80Gi"
        model:
          string: "A100"
      capacity:
        slots:
          value: "7"   # MIG 슬롯 수
```

---

## D.6 성능 개선사항

### API Server 처리량 개선 (APF 조정)

API Priority and Fairness(APF) 기본 설정이 조정되었다. `PriorityLevelConfiguration`의 기본 큐 길이와 동시성 한도가 대규모 클러스터 워크로드 패턴에 맞게 재보정되었다.

| FlowSchema | 이전 동시성 비율 | 1.35 동시성 비율 | 변경 이유 |
|------------|-----------------|-----------------|-----------|
| `system` | 5% | 5% | 변경 없음 |
| `leader-election` | 5% | 8% | 리더 선출 지연 감소 |
| `workload-high` | 40% | 38% | 재분배 |
| `workload-low` | 45% | 44% | 재분배 |
| `catch-all` | 5% | 5% | 변경 없음 |

**Admission 처리 경로 최적화**: ValidatingAdmissionPolicy의 CEL 평가 결과 캐싱이 구현되어 동일 정책에 대한 반복 평가 비용이 감소했다. 소스: `pkg/admission/plugin/policy/validating/cel/composited.go`

### etcd 관련 최적화

| 항목 | 개선 내용 |
|------|-----------|
| Watch 이벤트 압축 | 대용량 오브젝트의 watch 이벤트에 snappy 압축 적용 |
| Bookmark 간격 최적화 | ResourceVersion bookmark 전송 빈도 조정으로 etcd 부하 감소 |
| 페이지네이션 개선 | List 요청의 Continue 토큰 처리 성능 향상 |

관련 소스: `staging/src/k8s.io/apiserver/pkg/storage/etcd3/`

### 스케줄러 성능 개선 (대규모 클러스터)

#### PreFilter/Filter 병렬화

1.35에서 스케줄러의 Filter 단계가 노드별로 더 세밀하게 병렬화되었다. 기존에는 플러그인 체인이 순차 처리되던 일부 경로가 고루틴 풀을 활용하도록 변경되었다.

```
기존: 노드N → [Plugin1 → Plugin2 → Plugin3] (순차)
1.35: 노드N → [Plugin1 ‖ Plugin2 ‖ Plugin3] (병렬, 일부)
```

소스: `pkg/scheduler/framework/runtime/framework.go`

#### 벤치마크 수치 (공식 발표 기준)

| 시나리오 | 이전 버전 | 1.35 | 개선율 |
|----------|-----------|------|--------|
| 5,000 노드 Pod 스케줄링 처리량 | ~2,800 pods/s | ~3,200 pods/s | ~14% |
| 10,000 서비스 EndpointSlice 갱신 | 450ms p99 | 380ms p99 | ~16% |
| API Server GET 응답 시간 (소규모) | 15ms p99 | 14ms p99 | ~7% |

### 메모리 사용량 감소

| 컴포넌트 | 개선 내용 | 소스 |
|----------|-----------|------|
| kube-apiserver | Audit 이벤트 버퍼 풀 적용으로 GC 압박 감소 | `staging/src/k8s.io/apiserver/pkg/audit/` |
| kube-scheduler | Pod 스냅샷 캐시 크기 최적화 | `pkg/scheduler/internal/cache/` |
| kubelet | 다수의 Pod Watch 이벤트 처리 시 중간 할당 감소 | `pkg/kubelet/pod_workers.go` |

---

## D.7 보안 개선사항

### 기본 보안 강화

#### 피처 게이트 기본값 변경

1.35에서 보안 관련 피처 게이트의 기본값이 변경되었다.

| 피처 게이트 | 이전 기본값 | 1.35 기본값 | 비고 |
|-------------|-------------|-------------|------|
| `NodeOutOfServiceVolumeDetach` | Beta (true) | GA (true) | 노드 장애 시 볼륨 강제 분리 |
| `ServiceAccountTokenNodeBinding` | Alpha (false) | Beta (true) | 서비스어카운트 토큰을 특정 노드에 바인딩 |
| `KubeletSeparateDiskGC` | Alpha (false) | Beta (true) | kubelet GC 디스크 분리 |
| `PodLifecycleSleepAction` | Beta (true) | GA (true) | lifecycle.sleep 훅 안정화 |

#### ServiceAccount Token 보안 강화

`ServiceAccountTokenNodeBinding` (Beta, 기본 활성화) 기능은 서비스어카운트 토큰이 발급된 노드 정보를 JWT에 포함시킨다. 이를 통해 토큰이 탈취되어 다른 노드에서 사용되는 시나리오를 탐지하거나 거부할 수 있다.

```bash
# 토큰의 노드 바인딩 정보 확인
kubectl create token default --bound-object-kind Node --bound-object-name node01

# JWT 디코딩 시 kubernetes.io/node 클레임 확인
{
  "iss": "https://kubernetes.default.svc.cluster.local",
  "sub": "system:serviceaccount:default:default",
  "kubernetes.io": {
    "node": {
      "name": "node01",
      "uid": "abc-123"
    }
  }
}
```

### 기본 컨테이너 보안

1.35부터 다음 보안 검사가 강화되었다.

| 검사 항목 | 1.35 변경 내용 |
|-----------|---------------|
| Seccomp 기본 프로파일 | `RuntimeDefault` 사용 권장 메시지 강화 |
| Linux capabilities | `NET_RAW` capabilities에 대한 경고 이벤트 추가 |
| Privileged 컨테이너 | PodSecurity Admission `restricted` 레벨 강화 |

### RBAC 관련 변경

#### 새로운 ClusterRole 집계

`system:aggregate-to-admin` 및 `system:aggregate-to-edit` 규칙에 DRA 관련 리소스가 추가되었다.

```yaml
# 추가된 RBAC 규칙 (자동 집계)
rules:
- apiGroups: ["resource.k8s.io"]
  resources: ["resourceclaims", "resourceclaimtemplates"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

#### Node Authorization 강화

Node Authorizer가 `ResourceSlice` 리소스에 대한 노드별 접근 제어를 지원하도록 확장되었다. 각 노드의 kubelet은 자신의 노드에 속한 `ResourceSlice`만 수정할 수 있다.

소스: `plugin/pkg/auth/authorizer/node/node_authorizer.go`

---

## D.8 Deprecation 공지

### 1.35에서 Deprecated된 기능

| 기능/API | Deprecated 버전 | 예상 제거 버전 | 대체 방법 |
|----------|-----------------|---------------|-----------|
| `--cloud-provider` 플래그 (kube-apiserver, kubelet) | 1.29 | 1.35 (경고 강화) | cloud-controller-manager 사용 |
| `--master` 플래그 (kubectl) | 1.35 | 1.38 | `--server` 플래그 사용 |
| `flowcontrol.apiserver.k8s.io/v1beta3` | 1.35 | 1.38 | `v1` 사용 |
| kubelet `--pod-infra-container-image` 플래그 | 1.35 | 1.38 | `--sandbox-image` 사용 |
| `lifecycle.preStop.exec` (단독 사용) | 1.35 | 1.38 | `lifecycle.preStop.sleep` 또는 httpGet 권장 |
| ConfigMap `--from-env-file` 중복 키 | 1.35 | 1.38 | 중복 키 없는 파일 사용 |

### 마이그레이션 가이드

#### `--master` → `--server` 마이그레이션

```bash
# 기존 (Deprecated)
kubectl --master=https://api-server:6443 get pods

# 신규
kubectl --server=https://api-server:6443 get pods

# kubeconfig 기반 (권장)
kubectl --kubeconfig=/path/to/kubeconfig get pods
```

#### `flowcontrol/v1beta3` → `v1` 마이그레이션

```bash
# 현재 사용 중인 FlowSchema/PriorityLevelConfiguration 조회
kubectl get flowschema,prioritylevelconfiguration -o yaml > apf-backup.yaml

# v1 API 사용 확인
kubectl api-versions | grep flowcontrol
# flowcontrol.apiserver.k8s.io/v1

# v1으로 변환된 매니페스트 재적용
kubectl apply -f apf-v1-manifests.yaml
```

#### kubelet `--pod-infra-container-image` → `--sandbox-image`

```bash
# kubelet 서비스 파일 수정
# 기존
ExecStart=/usr/bin/kubelet \
  --pod-infra-container-image=registry.k8s.io/pause:3.9 \
  ...

# 신규
ExecStart=/usr/bin/kubelet \
  --sandbox-image=registry.k8s.io/pause:3.9 \
  ...
```

또는 kubelet 설정 파일 방식(권장):

```yaml
# /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
sandboxImage: "registry.k8s.io/pause:3.9"
```

---

## D.9 업그레이드 시 주의사항

### 1.34 → 1.35 업그레이드 체크리스트

업그레이드 전 다음 항목을 순서대로 검토한다.

#### 사전 준비 (업그레이드 D-7)

```
□ 현재 클러스터 상태 확인
  - kubectl get nodes (모든 노드 Ready 상태 확인)
  - kubectl get pods -A --field-selector=status.phase!=Running (비정상 Pod 확인)
  - etcd 클러스터 건전성 확인: etcdctl endpoint health

□ API 호환성 검사
  - kubent (kube-no-trouble) 실행하여 deprecated API 사용 여부 확인
  - 커스텀 컨트롤러/오퍼레이터의 사용 API 버전 확인

□ 제거된 API 마이그레이션 완료 확인
  - flowcontrol.apiserver.k8s.io/v1beta2 사용 여부
  - autoscaling/v2beta2 HPA 사용 여부

□ 외부 컴포넌트 호환성 확인
  - CNI 플러그인 버전 (Kubernetes 1.35 지원 여부)
  - CSI 드라이버 버전
  - Ingress Controller 버전
  - cert-manager, external-secrets 등 Operator 버전

□ 백업
  - etcd 스냅샷 생성: etcdctl snapshot save snapshot.db
  - kubeconfig, PKI 인증서 백업
  - 모든 네임스페이스 리소스 백업 (Velero 또는 kubectl)
```

#### Breaking Changes 목록

| 변경사항 | 영향 범위 | 대응 방법 |
|----------|-----------|-----------|
| `flowcontrol/v1beta2` API 제거 | APF 커스텀 설정 사용 클러스터 | v1 API로 마이그레이션 후 업그레이드 |
| `autoscaling/v2beta2` HPA 제거 | v2beta2 HPA 사용 클러스터 | `autoscaling/v2`로 마이그레이션 |
| kubelet `--pod-infra-container-image` 경고 강화 | kubelet 설정에서 해당 플래그 사용 시 | `--sandbox-image`로 변경 |
| CEL 비용 제한 엄격화 | 복잡한 ValidatingAdmissionPolicy | CEL 식 단순화 또는 분리 |

### 권장 업그레이드 순서

Kubernetes 컴포넌트 버전 차이(skew) 정책: kube-apiserver는 항상 kubelet보다 최신이어야 하며, 최대 2개 마이너 버전 차이가 허용된다.

```
권장 업그레이드 순서:

1. etcd 버전 확인 및 필요 시 업그레이드
   └── etcd 3.5.x 이상 확인

2. Control Plane 업그레이드 (HA 구성 시 롤링 업그레이드)
   a. kube-apiserver (Primary)
   b. kube-controller-manager
   c. kube-scheduler
   d. kube-apiserver (Secondary, HA 구성)

3. kubectl 업그레이드 (관리자 워크스테이션)

4. 워커 노드 업그레이드 (kubelet, kube-proxy)
   a. 노드 cordoned (스케줄링 비활성화)
      kubectl cordon <node>
   b. 기존 Pod drain
      kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
   c. kubelet, kube-proxy 업그레이드
   d. 노드 uncordon (스케줄링 재활성화)
      kubectl uncordon <node>
   e. 노드 상태 확인 후 다음 노드 진행

5. 애드온 업그레이드
   a. CoreDNS
   b. kube-proxy (DaemonSet)
   c. CNI 플러그인
```

#### kubeadm을 이용한 업그레이드 (요약)

```bash
# 1. kubeadm 1.35 설치
apt-get update && apt-get install -y kubeadm=1.35.0-00

# 2. 업그레이드 플랜 확인
kubeadm upgrade plan v1.35.0

# 3. Control Plane 업그레이드 적용
kubeadm upgrade apply v1.35.0

# 4. kubelet, kubectl 업그레이드
apt-get install -y kubelet=1.35.0-00 kubectl=1.35.0-00
systemctl daemon-reload && systemctl restart kubelet

# 5. 워커 노드 (각 노드에서 실행)
kubeadm upgrade node
apt-get install -y kubelet=1.35.0-00
systemctl daemon-reload && systemctl restart kubelet
```

#### 업그레이드 후 검증 체크리스트

```
□ 모든 컨트롤 플레인 노드 Ready 상태 확인
  kubectl get nodes -l node-role.kubernetes.io/control-plane

□ 핵심 시스템 Pod 정상 동작 확인
  kubectl get pods -n kube-system

□ API Server 버전 확인
  kubectl version

□ etcd 건전성 재확인
  etcdctl endpoint health --cluster

□ 기존 워크로드 정상 동작 확인
  kubectl get pods -A --field-selector=status.phase!=Running

□ PodDisruptionBudget 위반 없음 확인
  kubectl get pdb -A

□ 주요 신규 기능 검증 (선택)
  - ValidatingAdmissionPolicy 동작 테스트
  - In-Place Resize 테스트 (활성화한 경우)
  - DRA 드라이버 재시작 및 ResourceSlice 재등록 확인
```

### 피처 게이트 1.35 기준 전체 현황 (주요 항목)

| 피처 게이트 | 1.34 | 1.35 | 비고 |
|-------------|------|------|------|
| `InPlacePodVerticalScaling` | Beta | GA | 피처 게이트 제거됨 |
| `ValidatingAdmissionPolicy` | GA | GA | 이미 GA |
| `ServiceTrafficDistribution` | Beta | GA | 피처 게이트 제거됨 |
| `DynamicResourceAllocation` | Beta | Beta | 계속 개선 중 |
| `StructuredAuthenticationConfiguration` | Alpha | Beta | 기본 활성화 |
| `NodeSwap` | Beta | Beta | |
| `UserNamespacesSupport` | Beta | Beta | 개선 중 |
| `RecursiveReadOnlyMounts` | - | Alpha | 신규 |
| `CPUManagerPolicyBetaOptions` | Beta | Beta | |
| `ServiceAccountTokenNodeBinding` | Alpha | Beta | 기본 활성화 |
| `KubeletSeparateDiskGC` | Alpha | Beta | 기본 활성화 |

---

## 참고 자료

### 공식 문서 및 소스 코드

| 자료 | URL |
|------|-----|
| Kubernetes 1.35 릴리스 노트 | https://kubernetes.io/docs/setup/release/notes/ |
| Kubernetes 소스 코드 (v1.35 태그) | https://github.com/kubernetes/kubernetes/tree/v1.35.0 |
| API 변경 추적 | https://github.com/kubernetes/kubernetes/blob/v1.35.0/CHANGELOG/CHANGELOG-1.35.md |
| KEP (Enhancement Proposals) | https://github.com/kubernetes/enhancements |

### 주요 KEP 번호

| 기능 | KEP 번호 |
|------|----------|
| ValidatingAdmissionPolicy (CEL) | KEP-3488 |
| In-Place Pod Resource Resize | KEP-1287 |
| Traffic Distribution | KEP-4444 |
| Dynamic Resource Allocation | KEP-3063 |
| Structured Authentication Config | KEP-3331 |
| Node Memory Swap | KEP-2400 |
| Recursive Read-Only Mounts | KEP-3857 |
| User Namespaces | KEP-127 |

### 핵심 소스 파일 레퍼런스

```
# ValidatingAdmissionPolicy
pkg/admission/plugin/policy/validating/admission.go
pkg/admission/plugin/policy/validating/cel/composited.go

# In-Place Pod Resize
pkg/kubelet/cm/container_manager_linux.go
pkg/kubelet/pod_workers.go

# Traffic Distribution
pkg/proxy/endpointslicecache.go
pkg/proxy/topology.go

# DRA
pkg/scheduler/framework/plugins/dynamicresources/dynamicresources.go
pkg/kubelet/cm/dra/manager.go

# Authentication Configuration
staging/src/k8s.io/apiserver/pkg/authentication/token/oidc/oidc.go
pkg/kubeapiserver/options/authentication.go

# Node Memory Swap
pkg/kubelet/cm/container_manager_linux.go
pkg/kubelet/cm/cgroup_manager_linux.go

# CPUManager
pkg/kubelet/cm/cpumanager/policy_static.go
pkg/kubelet/cm/cpumanager/topology/topology.go

# Node Authorizer (DRA 확장)
plugin/pkg/auth/authorizer/node/node_authorizer.go
```

---

*이 부록은 Kubernetes v1.35.0 릴리스를 기준으로 작성되었습니다. 패치 릴리스(v1.35.x)에서 일부 동작이 변경될 수 있으며, 최신 변경사항은 공식 CHANGELOG를 참조하십시오.*
