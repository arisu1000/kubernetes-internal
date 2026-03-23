# Kubernetes 소스 코드 경로 참조

> 기준: kubernetes/kubernetes v1.35
> GitHub: https://github.com/kubernetes/kubernetes/tree/v1.35.0

## 컴포넌트 진입점 (cmd/)

| 컴포넌트 | 소스 경로 |
|---------|----------|
| kube-apiserver | `cmd/kube-apiserver/` |
| kube-scheduler | `cmd/kube-scheduler/` |
| kube-controller-manager | `cmd/kube-controller-manager/` |
| kubelet | `cmd/kubelet/` |
| kube-proxy | `cmd/kube-proxy/` |
| kubectl | `cmd/kubectl/` |

## 핵심 패키지 (pkg/)

| 기능 | 소스 경로 |
|------|----------|
| API Server 핵심 | `pkg/apiserver/` |
| 스케줄러 | `pkg/scheduler/` |
| 스케줄링 프레임워크 | `pkg/scheduler/framework/` |
| 스케줄러 플러그인 | `pkg/scheduler/framework/plugins/` |
| 컨트롤러들 | `pkg/controller/` |
| ReplicaSet Controller | `pkg/controller/replicaset/` |
| Deployment Controller | `pkg/controller/deployment/` |
| StatefulSet Controller | `pkg/controller/statefulset/` |
| HPA Controller | `pkg/controller/podautoscaler/` |
| Node Controller | `pkg/controller/nodelifecycle/` |
| GC Controller | `pkg/controller/garbagecollector/` |
| kubelet 핵심 | `pkg/kubelet/` |
| PLEG | `pkg/kubelet/pleg/` |
| CRI 클라이언트 | `pkg/kubelet/cri/remote/` |
| Container Manager | `pkg/kubelet/cm/` |
| CPU Manager | `pkg/kubelet/cm/cpumanager/` |
| Memory Manager | `pkg/kubelet/cm/memorymanager/` |
| Device Manager | `pkg/kubelet/cm/devicemanager/` |
| Eviction Manager | `pkg/kubelet/eviction/` |
| Volume Manager | `pkg/kubelet/volumemanager/` |
| Probe Manager | `pkg/kubelet/prober/` |
| kube-proxy | `pkg/proxy/` |
| kube-proxy iptables | `pkg/proxy/iptables/` |
| kube-proxy IPVS | `pkg/proxy/ipvs/` |
| 볼륨 플러그인 | `pkg/volume/` |
| CSI 볼륨 | `pkg/volume/csi/` |
| etcd 스토리지 | `pkg/storage/etcd3/` |
| Watch 캐시 | `pkg/storage/cacher/` |
| Admission | `pkg/admission/` |
| Pod Security Admission | `pkg/admission/plugin/policy/pod_security/` |
| ValidatingAdmissionPolicy | `pkg/admission/plugin/policy/` |
| RBAC | `plugin/pkg/auth/authorizer/rbac/` |
| Service Account | `pkg/serviceaccount/` |
| CRD Server | `pkg/apiextensions-apiserver/` |

## Staging 라이브러리 (staging/src/k8s.io/)

| 라이브러리 | 소스 경로 |
|-----------|----------|
| API Server 공용 라이브러리 | `staging/src/k8s.io/apiserver/` |
| 인증 | `staging/src/k8s.io/apiserver/pkg/authentication/` |
| 인가 | `staging/src/k8s.io/apiserver/pkg/authorization/` |
| Audit | `staging/src/k8s.io/apiserver/pkg/audit/` |
| 엔드포인트 핸들러 | `staging/src/k8s.io/apiserver/pkg/endpoints/` |
| etcd3 스토리지 인터페이스 | `staging/src/k8s.io/apiserver/pkg/storage/` |
| client-go | `staging/src/k8s.io/client-go/` |
| Informer | `staging/src/k8s.io/client-go/informers/` |
| Cache (Reflector, DeltaFIFO) | `staging/src/k8s.io/client-go/tools/cache/` |
| WorkQueue | `staging/src/k8s.io/client-go/util/workqueue/` |
| Leader Election | `staging/src/k8s.io/client-go/tools/leaderelection/` |
| API 타입 시스템 | `staging/src/k8s.io/apimachinery/` |
| 컴포넌트 공통 기반 | `staging/src/k8s.io/component-base/` |
| 메트릭 | `staging/src/k8s.io/component-base/metrics/` |
| 로깅 | `staging/src/k8s.io/component-base/logs/` |
| CRD API Extensions | `staging/src/k8s.io/apiextensions-apiserver/` |

## API 타입 정의

| API 그룹 | 소스 경로 |
|---------|----------|
| Core API 타입 | `staging/src/k8s.io/api/core/v1/` |
| Apps API 타입 | `staging/src/k8s.io/api/apps/v1/` |
| 스토리지 레지스트리 | `pkg/registry/` |
| Core 스토리지 | `pkg/registry/core/` |
| Service IP 할당 | `pkg/registry/core/service/ipallocator/` |
