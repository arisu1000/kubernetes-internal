# 부록 A: 개발 환경 설정

Kubernetes 내부를 깊이 이해하려면 단순히 소스 코드를 읽는 것을 넘어 실제로 실행하고, 멈추고, 추적하고, 계측할 수 있는 환경이 필요하다. 이 부록은 Kubernetes 컴포넌트를 직접 디버깅하고 분석하기 위한 완전한 개발 환경 구성 방법을 다룬다. 로컬 멀티노드 클러스터부터 Go 레벨 디버거, 커널 레벨 추적 도구까지 순서대로 설명한다.

---

## A.1 kind로 멀티노드 클러스터 구성

### kind란 무엇인가

`kind`(Kubernetes IN Docker)는 Docker 컨테이너를 Kubernetes 노드로 사용하는 로컬 클러스터 도구다. 각 "노드"는 실제로 Docker 컨테이너이며, 그 안에서 systemd가 실행되고 kubelet이 동작한다. minikube와 달리 여러 컨트롤 플레인 노드와 워커 노드를 구성할 수 있어 실제 클러스터에 가까운 환경을 로컬에서 재현할 수 있다.

kind가 적합한 이유:
- 빠른 클러스터 생성/삭제 (1~2분 내외)
- 멀티노드 토폴로지 지원
- 커스텀 Kubernetes 이미지 사용 가능 (수정한 바이너리 탑재)
- CI 환경에서도 동일하게 동작
- 네트워크 플러그인(CNI) 교체 가능

### kind 설치

**macOS/Linux (Go 설치 필요):**

```bash
go install sigs.k8s.io/kind@v0.25.0
```

**Homebrew (macOS):**

```bash
brew install kind
```

**직접 바이너리 다운로드:**

```bash
# Linux amd64
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.25.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

설치 확인:

```bash
kind version
# kind v0.25.0 go1.23.x linux/amd64
```

Docker 데몬이 실행 중이어야 한다. kind는 Docker socket(`/var/run/docker.sock`)을 사용한다.

### 기본 클러스터 생성

설정 파일 없이 단일 노드 클러스터를 빠르게 생성할 수 있다:

```bash
kind create cluster --name dev
```

kubectl 컨텍스트가 자동으로 `kind-dev`로 설정된다:

```bash
kubectl cluster-info --context kind-dev
kubectl get nodes
```

클러스터 삭제:

```bash
kind delete cluster --name dev
```

### 멀티노드 클러스터 설정 (1 control-plane + 3 workers)

실제 운영 환경을 재현하려면 멀티노드 구성이 필수다. 다음 설정 파일로 컨트롤 플레인 1개, 워커 3개 클러스터를 생성한다:

```yaml
# kind-multinode.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: k8s-dev
nodes:
- role: control-plane
  # 컨트롤 플레인 노드에 extraPortMappings로 NodePort 서비스 접근
  extraPortMappings:
  - containerPort: 30000
    hostPort: 30000
    protocol: TCP
  - containerPort: 30001
    hostPort: 30001
    protocol: TCP
  # 추가 마운트: 로컬 디렉토리를 노드 내부와 공유
  extraMounts:
  - hostPath: /tmp/kind-shared
    containerPath: /shared
- role: worker
  extraMounts:
  - hostPath: /tmp/kind-shared
    containerPath: /shared
- role: worker
  extraMounts:
  - hostPath: /tmp/kind-shared
    containerPath: /shared
- role: worker
  extraMounts:
  - hostPath: /tmp/kind-shared
    containerPath: /shared
```

클러스터 생성:

```bash
mkdir -p /tmp/kind-shared
kind create cluster --config kind-multinode.yaml
```

생성 후 확인:

```bash
kubectl get nodes -o wide
# NAME                    STATUS   ROLES           AGE   VERSION
# k8s-dev-control-plane   Ready    control-plane   2m    v1.35.0
# k8s-dev-worker          Ready    <none>          90s   v1.35.0
# k8s-dev-worker2         Ready    <none>          90s   v1.35.0
# k8s-dev-worker3         Ready    <none>          90s   v1.35.0
```

### 커스텀 Kubernetes 버전 지정

특정 Kubernetes 버전을 사용하려면 `image` 필드를 지정한다:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  image: kindest/node:v1.35.0@sha256:<digest>
- role: worker
  image: kindest/node:v1.35.0@sha256:<digest>
- role: worker
  image: kindest/node:v1.35.0@sha256:<digest>
```

사용 가능한 이미지 목록은 [kind 릴리스 페이지](https://github.com/kubernetes-sigs/kind/releases)에서 확인한다.

### 직접 빌드한 바이너리를 kind 클러스터에 탑재

수정한 Kubernetes 컴포넌트를 kind 클러스터에서 실행하는 워크플로우:

**1단계: Kubernetes 빌드 (크로스 컴파일)**

```bash
# kubernetes 저장소에서
# kind 컨테이너는 linux/amd64 기반
KUBE_BUILD_PLATFORMS=linux/amd64 make WHAT=cmd/kube-apiserver
# 빌드 결과: _output/bin/kube-apiserver
```

**2단계: kind 노드 이미지 빌드**

kind는 로컬 Kubernetes 빌드로 노드 이미지를 만드는 명령어를 제공한다:

```bash
# kubernetes 저장소 루트에서
kind build node-image --image my-k8s:dev
```

**3단계: 커스텀 이미지로 클러스터 생성**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  image: my-k8s:dev
- role: worker
  image: my-k8s:dev
```

```bash
kind create cluster --config custom-image.yaml
```

### 포트 포워딩과 서비스 노출

kind 클러스터 내부 서비스를 호스트에서 접근하는 방법:

**방법 1: kubectl port-forward**

```bash
# Pod 직접 포워딩
kubectl port-forward pod/my-pod 8080:8080

# 서비스 포워딩
kubectl port-forward svc/my-service 8080:80
```

**방법 2: extraPortMappings (NodePort)**

설정 파일에서 미리 지정한 포트 매핑을 사용한다:

```yaml
extraPortMappings:
- containerPort: 30080  # 노드의 NodePort
  hostPort: 8080        # 호스트에서 접근할 포트
  listenAddress: "0.0.0.0"
  protocol: TCP
```

NodePort 서비스를 30080으로 노출하면 호스트의 `localhost:8080`으로 접근 가능하다.

**방법 3: Ingress Controller 설정**

kind 공식 문서의 Ingress 설정:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
```

### kind 네트워킹 구조

kind는 Docker의 bridge 네트워킹을 기반으로 한다. 기본 구성:

```
호스트 네트워크 (172.18.0.0/16 기본값)
├── kind-control-plane  172.18.0.2
├── kind-worker         172.18.0.3
├── kind-worker2        172.18.0.4
└── kind-worker3        172.18.0.5
```

컨테이너 간 통신은 Docker bridge `kind`를 통해 이루어진다:

```bash
# 브리지 확인
docker network inspect kind

# 각 노드의 IP 확인
docker inspect -f '{{.NetworkSettings.Networks.kind.IPAddress}}' k8s-dev-control-plane
```

kind 내부의 Pod 네트워크는 CNI에 의해 관리된다. 기본 CNI는 `kindnet`(kind 자체 구현)이며, 커스텀 CNI(Calico, Cilium 등)로 교체할 수 있다:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  # 기본 CNI 비활성화 (커스텀 CNI 설치 전까지 NotReady 상태)
  disableDefaultCNI: true
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
```

Cilium 설치 예시:

```bash
kind create cluster --config no-cni.yaml
# Cilium CLI로 설치
cilium install --version v1.15.0
cilium status --wait
```

### kubeadm 설정 패치

kind는 내부적으로 kubeadm을 사용한다. `kubeadmConfigPatches`로 kubeadm 설정을 수정할 수 있다:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: ClusterConfiguration
    apiServer:
      extraArgs:
        # API 서버에 추가 플래그 전달
        feature-gates: "InPlacePodVerticalScaling=true"
        audit-log-path: "/var/log/kubernetes/audit.log"
        audit-log-maxage: "30"
    etcd:
      local:
        extraArgs:
          # etcd 메트릭 노출
          metrics: extensive
```

---

## A.2 Delve로 Kubernetes 컴포넌트 원격 디버깅

### Delve란 무엇인가

Delve(`dlv`)는 Go 언어 전용 디버거다. GDB보다 Go 런타임을 더 잘 이해하며, goroutine 스택 추적, 인터페이스 값 검사, 채널 상태 확인 등 Go 특화 기능을 제공한다. Kubernetes 컴포넌트는 모두 Go로 작성되었으므로 Delve가 최적의 선택이다.

### Delve 설치

```bash
go install github.com/go-delve/delve/cmd/dlv@latest
```

설치 확인:

```bash
dlv version
# Delve Debugger
# Version: 1.23.x
# Build: ...
```

**macOS에서 코드 서명 문제 해결:**

macOS는 디버거가 다른 프로세스에 attach하려면 특별한 권한이 필요하다:

```bash
# SIP가 활성화된 경우 codesign 필요
sudo /usr/sbin/DevToolsSecurity -enable
# 또는 dlv를 entitlements로 서명
```

리눅스에서는 이런 제약이 없다.

### Go 디버그 빌드

프로덕션 Go 바이너리는 최적화와 인라이닝이 적용되어 있어 디버깅이 어렵다. Kubernetes Makefile은 `DBG=1` 플래그로 디버그 빌드를 지원한다:

```bash
# kubernetes 저장소 루트에서
make WHAT=cmd/kube-apiserver DBG=1

# DBG=1은 내부적으로 다음을 전달:
# -gcflags="all=-N -l"
# -N: 최적화 비활성화
# -l: 인라이닝 비활성화

# 빌드 결과
ls -la _output/bin/kube-apiserver
```

여러 컴포넌트 동시 빌드:

```bash
make WHAT="cmd/kube-apiserver cmd/kube-scheduler cmd/kube-controller-manager" DBG=1
```

특정 패키지만 디버그 빌드:

```bash
go build -gcflags="all=-N -l" -o ./kube-apiserver ./cmd/kube-apiserver/
```

### 로컬에서 Delve로 kube-apiserver 실행

가장 단순한 방법은 Delve로 바이너리를 직접 실행하는 것이다:

```bash
dlv exec ./_output/bin/kube-apiserver \
  --headless \
  --listen=:2345 \
  --api-version=2 \
  --log \
  -- \
  --etcd-servers=http://localhost:2379 \
  --secure-port=6443 \
  --service-account-key-file=/path/to/sa.pub \
  --service-account-signing-key-file=/path/to/sa.key \
  --service-account-issuer=https://kubernetes.default.svc
```

플래그 설명:
- `--headless`: GUI 없이 원격 클라이언트 연결 대기
- `--listen=:2345`: 디버그 포트 (기본값 2345)
- `--api-version=2`: DAP(Debug Adapter Protocol) 버전 2 사용
- `--log`: Delve 자체 로그 출력
- `--` 이후: 실제 kube-apiserver에 전달할 플래그

### kind 클러스터의 컴포넌트에 Delve 연결

실행 중인 kube-apiserver에 Delve를 attach하는 방법:

**1단계: kind 컨테이너에 Delve 설치**

```bash
# kind 컨트롤 플레인 컨테이너에 접속
docker exec -it k8s-dev-control-plane bash

# 컨테이너 내부에서 Delve 설치
apt-get update && apt-get install -y golang-go
go install github.com/go-delve/delve/cmd/dlv@latest

# 또는 미리 빌드된 바이너리 복사
docker cp $(which dlv) k8s-dev-control-plane:/usr/local/bin/dlv
```

**2단계: kube-apiserver PID 찾기**

```bash
docker exec k8s-dev-control-plane pgrep kube-apiserver
# 예: 1234
```

**3단계: Delve attach**

```bash
docker exec -it k8s-dev-control-plane \
  dlv attach 1234 \
  --headless \
  --listen=:2345 \
  --api-version=2
```

**4단계: 포트 포워딩**

kind 컨테이너의 2345 포트를 호스트로 포워딩:

```bash
# 백그라운드에서 실행
docker exec -d k8s-dev-control-plane socat TCP-LISTEN:2345,fork TCP:localhost:2345

# 또는 SSH 터널링 사용
ssh -L 2345:localhost:2345 root@$(docker inspect -f '{{.NetworkSettings.Networks.kind.IPAddress}}' k8s-dev-control-plane)
```

더 간단한 방법 - kind 클러스터 생성 시 포트 매핑:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 2345
    hostPort: 2345
    protocol: TCP
```

### VS Code에서 원격 디버깅 설정

`.vscode/launch.json` 파일을 Kubernetes 저장소 루트에 생성한다:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Delve: kube-apiserver (remote)",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "remotePath": "${workspaceFolder}",
      "port": 2345,
      "host": "127.0.0.1",
      "showLog": true,
      "trace": "verbose",
      "apiVersion": 2,
      "dlvLoadConfig": {
        "followPointers": true,
        "maxVariableRecurse": 3,
        "maxStringLen": 400,
        "maxArrayValues": 64,
        "maxStructFields": -1
      }
    },
    {
      "name": "Delve: kube-scheduler (remote)",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "remotePath": "${workspaceFolder}",
      "port": 2346,
      "host": "127.0.0.1",
      "showLog": true,
      "apiVersion": 2
    },
    {
      "name": "Delve: kubelet (remote)",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "remotePath": "${workspaceFolder}",
      "port": 2347,
      "host": "127.0.0.1",
      "showLog": true,
      "apiVersion": 2
    }
  ]
}
```

VS Code에서 `Run and Debug` 패널을 열고 원하는 구성을 선택한 후 `F5`를 누른다.

### GoLand에서 원격 디버깅 설정

1. `Run > Edit Configurations` 메뉴
2. `+` 버튼 클릭 → `Go Remote` 선택
3. 설정:
   - Name: `kube-apiserver remote`
   - Host: `127.0.0.1`
   - Port: `2345`
4. `Apply` 후 디버그 실행

### 실전 브레이크포인트 예시

**예시 1: Admission Controller 추적**

Admission webhook이 호출되는 시점을 추적:

```
파일: pkg/admission/plugin/webhook/validating/dispatcher.go
함수: Dispatch()

파일: plugin/pkg/admission/resourcequota/admission.go
함수: Admit()
```

Delve CLI에서 직접 브레이크포인트 설정:

```bash
# Delve CLI 연결
dlv connect localhost:2345

# 함수에 브레이크포인트 설정
(dlv) break k8s.io/kubernetes/plugin/pkg/admission/resourcequota.(*QuotaAdmission).Admit

# 특정 파일의 특정 줄에 설정
(dlv) break pkg/admission/plugin/webhook/validating/dispatcher.go:127

# 실행 재개
(dlv) continue

# 브레이크포인트 도달 시 변수 출력
(dlv) print a  # AdmissionAttributes 출력
(dlv) print a.GetObject()
```

**예시 2: Watch Cache 동작 추적**

Watch 이벤트가 캐시에 저장되는 과정:

```
파일: pkg/storage/cacher/cacher.go
함수: processEvent()

파일: pkg/storage/cacher/watch_cache.go
함수: Add()
```

```bash
(dlv) break k8s.io/kubernetes/pkg/storage/cacher.(*watchCache).Add
(dlv) continue

# 도달 후
(dlv) locals
(dlv) print event
(dlv) stack  # 콜스택 출력
```

**예시 3: 스케줄러 필터링 과정 추적**

Pod가 Node에서 필터링되는 과정:

```
파일: pkg/scheduler/framework/runtime/framework.go
함수: RunFilterPlugins()
```

```bash
(dlv) break k8s.io/kubernetes/pkg/scheduler/framework/runtime.(*frameworkImpl).RunFilterPlugins
(dlv) condition 1 pod.Name == "my-test-pod"  # 특정 Pod에만 적용
(dlv) continue
```

**유용한 Delve 명령어 정리:**

```bash
(dlv) help              # 모든 명령어 목록
(dlv) goroutines        # 모든 goroutine 목록
(dlv) goroutine 42      # 특정 goroutine으로 전환
(dlv) goroutine 42 bt   # 특정 goroutine의 스택 트레이스
(dlv) stack             # 현재 goroutine 스택
(dlv) frame 3           # 특정 프레임으로 전환
(dlv) locals            # 로컬 변수 출력
(dlv) args              # 함수 인자 출력
(dlv) print <expr>      # 표현식 평가 및 출력
(dlv) set <var> = <val> # 변수 값 변경
(dlv) next              # 다음 줄로 이동 (step over)
(dlv) step              # 함수 내부로 진입 (step in)
(dlv) stepout           # 현재 함수 탈출 (step out)
(dlv) continue          # 다음 브레이크포인트까지 실행
(dlv) breakpoints       # 설정된 브레이크포인트 목록
(dlv) clear 1           # 브레이크포인트 1번 삭제
(dlv) on 1 print pod.Name  # 브레이크포인트 1번 도달 시 자동 출력
```

---

## A.3 strace로 시스템콜 추적

### strace 소개

`strace`는 프로세스가 호출하는 시스템콜과 수신하는 시그널을 추적하는 도구다. Kubernetes 컴포넌트가 커널과 어떻게 상호작용하는지 이해하는 데 매우 유용하다. 특히:
- 파일 I/O 패턴 분석
- 네트워크 연결 추적
- 컨테이너 생성 시 namespace/cgroup 설정 과정
- 성능 병목 파악

**설치:**

```bash
# Debian/Ubuntu
sudo apt-get install strace

# RHEL/CentOS
sudo yum install strace

# Arch Linux
sudo pacman -S strace
```

### kubelet 시스템콜 추적

실행 중인 kubelet에 attach하여 시스템콜을 추적한다:

```bash
# kubelet PID 확인
KUBELET_PID=$(pgrep kubelet)
echo "kubelet PID: $KUBELET_PID"

# 모든 시스템콜 추적 (자식 프로세스 포함, -f)
strace -p $KUBELET_PID -f 2>&1 | head -100

# 특정 시스템콜만 추적 (파일 관련)
strace -p $KUBELET_PID \
  -e trace=openat,read,write,close \
  -f \
  -o /tmp/kubelet-syscalls.txt
```

**출력 예시:**

```
[pid 12345] openat(AT_FDCWD, "/sys/fs/cgroup/memory/kubepods/pod-abc123/memory.limit_in_bytes", O_WRONLY|O_CREAT|O_TRUNC, 0666) = 7
[pid 12345] write(7, "1073741824\n", 11) = 11
[pid 12345] close(7) = 0
```

### 시스템콜 카테고리별 추적

**파일시스템 관련:**

```bash
strace -p $(pgrep kubelet) \
  -e trace=openat,read,write,close,stat,fstat,lstat,mkdir,rmdir,unlink \
  -f -tt \  # -tt: 마이크로초 단위 타임스탬프
  2>&1 | grep -v "ENOENT"  # 존재하지 않는 파일 오류 제외
```

**네트워크 관련:**

```bash
strace -p $(pgrep kubelet) \
  -e trace=network \
  -f -tt \
  2>&1
```

이 명령으로 kubelet이 API 서버와 통신하는 connect(), send(), recv() 호출을 볼 수 있다.

**프로세스 생성 관련:**

```bash
strace -p $(pgrep kubelet) \
  -e trace=process \
  -f -tt \
  2>&1
```

**메모리 관련:**

```bash
strace -p $(pgrep kube-apiserver) \
  -e trace=mmap,munmap,brk,mprotect \
  -f 2>&1
```

### 컨테이너 생성 시 clone() 시스템콜 추적

컨테이너가 생성될 때 Linux namespace는 `clone()` 시스템콜의 플래그로 지정된다. containerd의 shim 프로세스를 추적하면 이 과정을 볼 수 있다:

```bash
# containerd-shim 프로세스 PID 확인
ps aux | grep containerd-shim

# 새로운 컨테이너 생성 시 clone 추적
# (kubectl run 등으로 Pod 생성하는 동안)
strace -e trace=clone,unshare,setns \
  -f \
  -p $(pgrep containerd) \
  2>&1 | grep -E "clone|unshare|setns"
```

**예상 출력:**

```
[pid 5678] clone(child_stack=NULL, flags=CLONE_NEWUTS|CLONE_NEWPID|CLONE_NEWNS|CLONE_NEWNET|CLONE_NEWIPC, ...) = 9012
```

플래그 해석:
- `CLONE_NEWUTS`: UTS namespace (hostname)
- `CLONE_NEWPID`: PID namespace
- `CLONE_NEWNS`: Mount namespace
- `CLONE_NEWNET`: Network namespace
- `CLONE_NEWIPC`: IPC namespace
- `CLONE_NEWUSER`: User namespace (rootless 컨테이너)

### cgroup 설정 추적

컨테이너 생성 시 cgroup 설정 과정을 추적한다:

```bash
# cgroup 관련 파일 쓰기 추적
strace -f -e trace=openat,write \
  -p $(pgrep containerd) \
  2>&1 | grep -E "cgroup|kubepods"
```

**예상 출력:**

```
openat(AT_FDCWD, "/sys/fs/cgroup/cpu/kubepods/besteffort/pod-xxx/cpu.shares", O_WRONLY) = 12
write(12, "102\n", 4) = 4
openat(AT_FDCWD, "/sys/fs/cgroup/memory/kubepods/besteffort/pod-xxx/memory.limit_in_bytes", O_WRONLY) = 13
write(13, "134217728\n", 10) = 10
```

### strace 통계 분석

시스템콜 빈도와 소요 시간 통계를 확인한다:

```bash
# -c: 시스템콜 카운트 및 시간 통계
strace -c -p $(pgrep kube-apiserver) -f &
STRACE_PID=$!
sleep 10
kill $STRACE_PID
```

**출력 예시:**

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 45.23    0.234521          12     19543           epoll_wait
 22.11    0.114532           8     14321           futex
 12.34    0.063980          15      4265           read
  8.90    0.046178          22      2099           write
  ...
```

### 특정 이벤트 발생 시점 추적

특정 파일에 대한 접근을 실시간으로 추적한다:

```bash
# /etc/kubernetes/pki 디렉토리 접근 추적
strace -p $(pgrep kube-apiserver) \
  -e trace=openat \
  -f 2>&1 | grep "pki"

# etcd 소켓 통신 추적
strace -p $(pgrep kube-apiserver) \
  -e trace=connect,send,recv,sendto,recvfrom \
  -f 2>&1 | grep "2379"  # etcd 포트
```

---

## A.4 bpftrace를 이용한 커널 함수 추적

### bpftrace 소개

`bpftrace`는 eBPF를 기반으로 한 고수준 추적 언어다. strace와 달리 커널 공간에서 직접 동작하므로 오버헤드가 훨씬 낮고, 커널 내부 함수까지 추적할 수 있다. awk와 유사한 문법을 사용한다.

**eBPF vs strace 비교:**

| 항목 | strace | bpftrace |
|------|--------|----------|
| 동작 위치 | 사용자 공간 (ptrace 사용) | 커널 공간 (eBPF) |
| 오버헤드 | 높음 (프로세스 중단) | 매우 낮음 |
| 추적 대상 | 시스템콜 | 커널 함수, 사용자 함수, tracepoint |
| 집계 기능 | 없음 | 히스토그램, 맵 집계 |

### bpftrace 설치

**Ubuntu/Debian:**

```bash
sudo apt-get install bpftrace

# 또는 최신 버전 소스 빌드
git clone https://github.com/bpftrace/bpftrace
cd bpftrace
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
sudo make install
```

**커널 헤더 설치 (필수):**

```bash
# Ubuntu/Debian
sudo apt-get install linux-headers-$(uname -r)

# RHEL/CentOS
sudo yum install kernel-devel-$(uname -r)
```

**확인:**

```bash
sudo bpftrace --version
# bpftrace v0.20.x

# 사용 가능한 probe 나열
sudo bpftrace -l 'kprobe:vfs_*'
```

### bpftrace 기본 문법

```
probe /filter/ {
    action
}
```

- `probe`: `kprobe`, `uprobe`, `tracepoint`, `perf_event` 등
- `filter`: 선택적 조건 (C 표현식)
- `action`: 실행할 코드

기본 내장 변수:
- `pid`: 현재 프로세스 PID
- `comm`: 현재 프로세스 이름
- `nsecs`: 나노초 타임스탬프
- `curtask`: 현재 task_struct 포인터
- `arg0`, `arg1`, ...: 함수 인자
- `retval`: 함수 반환값 (kretprobe에서)

### Kubernetes 관련 bpftrace 스크립트

**스크립트 1: cgroup memory.max 변경 추적**

cgroup v2에서 메모리 제한이 설정될 때 추적한다:

```bash
# /sys/fs/cgroup/memory.max 파일 쓰기 추적
sudo bpftrace -e '
tracepoint:syscalls:sys_enter_write
/str(args->buf) =~ "^[0-9]/" && comm == "containerd"/
{
    printf("[%s] write to fd=%d: %s\n", comm, args->fd, str(args->buf));
}
'
```

cgroup 메모리 제한 함수 직접 추적:

```bash
sudo bpftrace -e '
kprobe:mem_cgroup_write
{
    printf("[%s:%d] mem_cgroup_write called, arg0=0x%lx\n",
           comm, pid, arg0);
}
'
```

**스크립트 2: OverlayFS copy_up 추적**

컨테이너가 파일을 수정할 때 OverlayFS의 copy_up이 트리거된다. 이를 추적하면 어떤 파일이 컨테이너 레이어로 복사되는지 알 수 있다:

```bash
sudo bpftrace -e '
kprobe:ovl_copy_up
{
    printf("copy_up: pid=%d comm=%s\n", pid, comm);
}

kprobe:ovl_copy_up_start
{
    printf("copy_up_start: pid=%d comm=%s\n", pid, comm);
}
'
```

덴트리 이름까지 추적하는 더 상세한 버전:

```bash
cat << 'EOF' > /tmp/ovl-copy-up.bt
#include <linux/dcache.h>
#include <linux/fs.h>

kprobe:ovl_copy_up_start
{
    $dentry = (struct dentry *)arg0;
    printf("copy_up: %s (pid=%d, comm=%s)\n",
           str($dentry->d_name.name),
           pid,
           comm);
}
EOF

sudo bpftrace /tmp/ovl-copy-up.bt
```

**스크립트 3: veth pair 생성 추적**

Pod 네트워크 인터페이스(veth pair) 생성을 추적한다:

```bash
sudo bpftrace -e '
kprobe:rtnl_newlink
{
    printf("rtnl_newlink: pid=%d comm=%s\n", pid, comm);
}

kprobe:veth_newlink
{
    printf("veth_newlink: pid=%d comm=%s\n", pid, comm);
}
'
```

**스크립트 4: namespace 생성 추적**

컨테이너 생성 시 namespace 생성을 추적한다:

```bash
sudo bpftrace -e '
tracepoint:sched:sched_process_fork
/comm == "containerd-shim" || comm == "runc"/
{
    printf("fork: parent=%s(%d) -> child=%d\n",
           comm, pid, args->child_pid);
}

kprobe:copy_process
/comm == "runc"/
{
    printf("copy_process (namespace clone): pid=%d\n", pid);
}
'
```

**스크립트 5: kube-apiserver etcd 레이턴시 측정**

API 서버가 etcd에 요청을 보내는 레이턴시를 히스토그램으로 측정한다:

```bash
cat << 'EOF' > /tmp/etcd-latency.bt
uprobe:/proc/$(pgrep kube-apiserver)/root/usr/local/bin/kube-apiserver:
    "go.etcd.io/etcd/client/v3.(*Client).Get"
{
    @start[tid] = nsecs;
}

uretprobe:/proc/$(pgrep kube-apiserver)/root/usr/local/bin/kube-apiserver:
    "go.etcd.io/etcd/client/v3.(*Client).Get"
/@start[tid]/
{
    @latency = hist(nsecs - @start[tid]);
    delete(@start[tid]);
}

interval:s:5 {
    print(@latency);
    clear(@latency);
}
EOF

sudo bpftrace /tmp/etcd-latency.bt
```

**스크립트 6: TCP 연결 추적 (kubelet → API server)**

```bash
sudo bpftrace -e '
tracepoint:sock:inet_sock_set_state
/args->newstate == 1 && comm =~ "kubelet"/
{
    printf("TCP connect: %s -> %d.%d.%d.%d:%d\n",
           comm,
           (args->daddr >> 0) & 0xff,
           (args->daddr >> 8) & 0xff,
           (args->daddr >> 16) & 0xff,
           (args->daddr >> 24) & 0xff,
           args->dport);
}
'
```

**스크립트 7: 컨테이너 이탈 시도 감지 (보안 모니터링)**

```bash
sudo bpftrace -e '
kprobe:sys_setns
{
    printf("setns attempt: pid=%d comm=%s\n", pid, comm);
}

kprobe:sys_unshare
{
    printf("unshare attempt: pid=%d comm=%s\n", pid, comm);
}
'
```

### bpftrace 디버깅 팁

커널 함수 이름 확인:

```bash
# 사용 가능한 kprobe 검색
sudo bpftrace -l 'kprobe:ovl_*'
sudo bpftrace -l 'kprobe:mem_cgroup*'
sudo bpftrace -l 'tracepoint:syscalls:*'

# 함수 인자 확인
sudo bpftrace -lv 'tracepoint:syscalls:sys_enter_openat'
```

---

## A.5 perf로 CPU 성능 분석

### perf 소개

`perf`는 Linux 커널에 내장된 성능 분석 도구다. CPU 성능 카운터, 소프트웨어 이벤트, 커널 tracepoint를 사용하여 애플리케이션의 성능을 분석한다. Kubernetes 컴포넌트에서 CPU 병목, 함수 호출 빈도, 캐시 미스 등을 분석할 때 사용한다.

**설치:**

```bash
# Ubuntu/Debian
sudo apt-get install linux-perf
# 또는
sudo apt-get install linux-tools-common linux-tools-$(uname -r)

# RHEL/CentOS
sudo yum install perf
```

### kube-apiserver CPU 분석

**실시간 top 뷰:**

```bash
# kube-apiserver의 함수별 CPU 사용률 실시간 확인
sudo perf top -p $(pgrep kube-apiserver) \
  --no-children \
  --stdio

# 샘플링 주기 조절 (기본 4000Hz, 낮출수록 오버헤드 감소)
sudo perf top -p $(pgrep kube-apiserver) -F 99
```

**출력 예시:**

```
Samples: 12K of event 'cycles:ppp', 4000 Hz, Event count (approx.): 2987000000
Overhead  Shared Object         Symbol
  12.34%  kube-apiserver        [.] runtime.mallocgc
   8.90%  kube-apiserver        [.] runtime.gcDrain
   5.67%  kube-apiserver        [.] encoding/json.Marshal
   4.23%  kube-apiserver        [.] k8s.io/apiserver/pkg/storage/cacher.(*watchCache).processEvent
   ...
```

**perf record + report:**

```bash
# 30초간 샘플 수집
sudo perf record -p $(pgrep kube-apiserver) \
  -g \          # 콜그래프 기록
  -F 99 \       # 99Hz 샘플링
  --call-graph dwarf \  # DWARF 디버그 정보로 콜그래프
  sleep 30

# 보고서 생성
sudo perf report --stdio 2>&1 | head -100

# TUI로 보기
sudo perf report
```

### Flamegraph 생성

Flamegraph는 CPU 시간이 어느 함수 호출 경로에 얼마나 소요되는지 시각화한다.

**도구 설치:**

```bash
git clone https://github.com/brendangregg/FlameGraph
cd FlameGraph
```

**Flamegraph 생성 워크플로우:**

```bash
# 1. perf record (dwarf 콜그래프)
sudo perf record -p $(pgrep kube-apiserver) \
  -g --call-graph dwarf \
  -F 99 \
  -o /tmp/kube-apiserver.perf \
  sleep 60

# 2. perf script로 텍스트 변환
sudo perf script -i /tmp/kube-apiserver.perf > /tmp/kube-apiserver.perf.txt

# 3. FlameGraph stackcollapse
./stackcollapse-perf.pl /tmp/kube-apiserver.perf.txt > /tmp/kube-apiserver.folded

# 4. SVG 생성
./flamegraph.pl /tmp/kube-apiserver.folded > /tmp/kube-apiserver-flamegraph.svg

# 브라우저에서 열기
open /tmp/kube-apiserver-flamegraph.svg   # macOS
xdg-open /tmp/kube-apiserver-flamegraph.svg  # Linux
```

**Go 프로그램 전용 flamegraph (pprof):**

Kubernetes 컴포넌트는 `/debug/pprof` HTTP 엔드포인트를 제공한다:

```bash
# kube-apiserver pprof 활성화 확인 (기본 활성화)
kubectl proxy &
curl http://localhost:8001/debug/pprof/

# CPU 프로파일 30초 수집
curl http://localhost:8001/debug/pprof/profile?seconds=30 \
  -o /tmp/kube-apiserver-cpu.pprof

# 메모리 프로파일
curl http://localhost:8001/debug/pprof/heap \
  -o /tmp/kube-apiserver-heap.pprof

# goroutine 스택
curl http://localhost:8001/debug/pprof/goroutine?debug=2 \
  -o /tmp/kube-apiserver-goroutines.txt

# pprof 웹 UI
go tool pprof -http=:8080 /tmp/kube-apiserver-cpu.pprof
```

### CPI (Cycles Per Instruction) 분석

CPI는 CPU 효율성 지표다. 값이 높을수록 메모리 레이턴시, 분기 예측 실패 등으로 인한 대기가 많다는 의미다.

```bash
# CPI 측정
sudo perf stat -p $(pgrep kube-apiserver) \
  -e cycles,instructions,cache-misses,cache-references,branch-misses \
  sleep 10

# 출력 예시:
# 12,345,678,901  cycles
#  9,876,543,210  instructions  # 0.80 insn per cycle
#      1,234,567  cache-misses  # 5.23% of all cache refs
#     23,456,789  cache-references
#        123,456  branch-misses
```

**perf stat 해석 가이드:**

| CPI 범위 | 의미 |
|----------|------|
| ~1.0 | 이상적 (캐시 히트, 낮은 레이턴시) |
| 1.0~3.0 | 보통 (일부 메모리 대기) |
| 3.0~10.0 | 나쁨 (캐시 미스 많음) |
| >10.0 | 매우 나쁨 (메모리 병목) |

### 스케줄러 레이턴시 분석

```bash
# CPU 스케줄링 레이턴시 히스토그램
sudo perf sched record -p $(pgrep kube-apiserver) sleep 5
sudo perf sched latency 2>&1 | head -30

# 컨텍스트 스위치 추적
sudo perf record -e context-switches \
  -p $(pgrep kube-apiserver) \
  -g sleep 10
sudo perf report
```

---

## A.6 tcpdump/Wireshark로 네트워크 분석

### Pod 네트워크 패킷 캡처

Pod의 네트워크 인터페이스는 자체 network namespace에 있다. 호스트에서 직접 `eth0`를 캡처하면 Pod 트래픽은 보이지 않는다. Pod의 network namespace에 진입해서 캡처해야 한다.

**방법 1: nsenter를 이용한 캡처**

```bash
# Pod의 container PID 확인
POD_NAME="my-pod"
NAMESPACE="default"

# containerd 사용 시
crictl pods --name $POD_NAME
# 또는
POD_PID=$(kubectl get pod $POD_NAME -o jsonpath='{.status.containerStatuses[0].containerID}' | \
  xargs -I{} crictl inspect {} 2>/dev/null | \
  python3 -c "import sys,json; d=json.load(sys.stdin); print(d['info']['pid'])")

echo "Pod PID: $POD_PID"

# Pod의 network namespace에서 tcpdump 실행
sudo nsenter -t $POD_PID -n \
  tcpdump -i eth0 \
  -w /tmp/pod-capture.pcap \
  -n  # IP를 호스트명으로 변환하지 않음

# 특정 포트만 캡처
sudo nsenter -t $POD_PID -n \
  tcpdump -i eth0 \
  port 8080 or port 80 \
  -w /tmp/pod-http.pcap
```

**방법 2: kubectl debug를 이용한 캡처 (Kubernetes 1.25+)**

```bash
# debug 컨테이너 생성 (같은 네트워크 namespace 공유)
kubectl debug -it $POD_NAME \
  --image=nicolaka/netshoot \
  --target=main-container \
  -- tcpdump -i eth0 -w /tmp/capture.pcap

# 캡처 파일 로컬로 복사
kubectl cp $POD_NAME:/tmp/capture.pcap ./pod-capture.pcap
```

**방법 3: 호스트의 veth 인터페이스에서 캡처**

Pod에 대응하는 veth 인터페이스를 호스트에서 찾아 캡처한다:

```bash
# Pod의 eth0 인터페이스 인덱스 확인
POD_PID=12345
POD_ETH0_INDEX=$(sudo nsenter -t $POD_PID -n \
  ip link show eth0 | grep -oP '^\d+')
echo "Pod eth0 index: $POD_ETH0_INDEX"

# 호스트에서 해당 veth 찾기
HOST_VETH=$(ip link show | grep -B1 "if$POD_ETH0_INDEX" | \
  grep -oP 'veth\w+')
echo "Host veth: $HOST_VETH"

# 호스트의 veth에서 캡처
sudo tcpdump -i $HOST_VETH -w /tmp/veth-capture.pcap
```

### etcd gRPC 트래픽 분석

etcd와 kube-apiserver 사이의 gRPC 트래픽을 분석한다. etcd는 기본적으로 TLS를 사용하므로 평문 캡처와 복호화 두 가지 방법이 있다.

**방법 1: 평문 etcd 사용 (개발 환경)**

kind 클러스터에서 etcd를 평문으로 설정:

```yaml
# kubeadm 설정에서 etcd 평문 설정
kind: ClusterConfiguration
etcd:
  local:
    extraArgs:
      # TLS 비활성화 (개발 환경 전용)
      listen-client-urls: "http://0.0.0.0:2379"
      advertise-client-urls: "http://localhost:2379"
```

평문 gRPC 캡처 및 분석:

```bash
# etcd 포트 캡처
sudo tcpdump -i lo port 2379 -w /tmp/etcd.pcap

# Wireshark에서 gRPC 프로토콜로 분석
# Analyze > Decode As > gRPC
```

**방법 2: TLS 세션 키 덤프**

Go 프로그램은 `SSLKEYLOGFILE` 환경변수로 TLS 세션 키를 파일에 기록할 수 있다:

```bash
# kube-apiserver 재시작 시 환경변수 추가
# kind 클러스터의 static pod 설정 수정
docker exec k8s-dev-control-plane cat \
  /etc/kubernetes/manifests/kube-apiserver.yaml

# env 섹션에 추가:
# - name: SSLKEYLOGFILE
#   value: /tmp/tls-keys.log
```

Wireshark에서 세션 키 사용:
1. Edit > Preferences > Protocols > TLS
2. (Pre)-Master-Secret log filename: `/tmp/tls-keys.log`
3. 캡처 파일 다시 열기

### kube-proxy iptables 규칙 분석

kube-proxy가 생성한 iptables 규칙을 통과하는 패킷을 추적한다:

```bash
# iptables LOG 타겟 추가 (특정 서비스 트래픽)
SERVICE_IP=$(kubectl get svc my-service -o jsonpath='{.spec.clusterIP}')

iptables -t nat -I PREROUTING \
  -d $SERVICE_IP \
  -j LOG \
  --log-prefix "K8S-SVC: " \
  --log-level 4

# 커널 로그에서 확인
dmesg | grep "K8S-SVC"
journalctl -k | grep "K8S-SVC"

# 분석 후 규칙 제거
iptables -t nat -D PREROUTING \
  -d $SERVICE_IP \
  -j LOG \
  --log-prefix "K8S-SVC: " \
  --log-level 4
```

### Wireshark를 이용한 심층 분석

**원격 캡처 (SSH + Wireshark):**

```bash
# 서버에서 캡처한 내용을 로컬 Wireshark로 실시간 분석
ssh user@k8s-node \
  "sudo tcpdump -i eth0 -U -w - port 10250" | \
  wireshark -k -i -
```

**kubelet HTTPS 트래픽 분석:**

kubelet API 서버(포트 10250)의 트래픽 분석:

```bash
# kubelet 인증서 위치
ls /var/lib/kubelet/pki/

# 클라이언트 인증서 키로 복호화 가능
# Wireshark RSA Keys 설정:
# IP: kubelet IP
# Port: 10250
# Protocol: http
# Key File: /var/lib/kubelet/pki/kubelet.key
```

**gRPC 트래픽 분석 필터:**

Wireshark 디스플레이 필터 예시:

```
# gRPC 메서드 이름 필터
grpc.method_name contains "Watch"

# gRPC 상태 코드 필터
grpc.status_code != 0

# HTTP/2 헤더 필터
http2.headers.path == "/api/v1/pods"

# 특정 Pod 이름 필터 (HTTP 페이로드)
frame contains "pod-name-here"
```

### 네트워크 성능 분석

**Pod 간 대역폭 측정:**

```bash
# iperf3 서버 Pod
kubectl run iperf-server \
  --image=networkstatic/iperf3 \
  -- -s

# iperf3 클라이언트 Pod (다른 노드에 배치)
SERVER_IP=$(kubectl get pod iperf-server -o jsonpath='{.status.podIP}')
kubectl run iperf-client \
  --image=networkstatic/iperf3 \
  --restart=Never \
  -- -c $SERVER_IP -t 10 -P 8
```

**네트워크 레이턴시 분석:**

```bash
# Pod 간 레이턴시
kubectl exec -it iperf-client -- ping $SERVER_IP -c 100 | tail -5
# round-trip min/avg/max/stddev = 0.123/0.234/1.234/0.089 ms
```

---

## A.7 통합 디버깅 워크플로우

### 시나리오: Pod 생성 전체 과정 추적

Pod가 생성될 때 일어나는 모든 일을 다양한 도구로 동시에 추적하는 방법:

**터미널 1: API 서버 요청 추적 (Delve)**

```bash
# pkg/registry/core/pod/storage/storage.go의 Create 함수에 브레이크포인트
dlv connect localhost:2345
(dlv) break k8s.io/kubernetes/pkg/registry/core/pod/storage.(*REST).Create
(dlv) continue
```

**터미널 2: etcd 쓰기 추적 (strace)**

```bash
strace -p $(pgrep etcd) \
  -e trace=write \
  -f 2>&1 | grep -v "EAGAIN"
```

**터미널 3: kubelet 활동 추적 (bpftrace)**

```bash
sudo bpftrace -e '
kprobe:rtnl_newlink /comm == "containerd"/
{
    printf("[veth] created by %s:%d\n", comm, pid);
}

kprobe:ovl_copy_up_start
/comm == "containerd"/
{
    printf("[overlayfs] copy_up by %s:%d\n", comm, pid);
}
'
```

**터미널 4: 네트워크 설정 추적 (tcpdump)**

```bash
sudo tcpdump -i docker0 \
  -n \
  "arp or icmp" \
  -w /tmp/pod-network-setup.pcap
```

**터미널 5: Pod 생성 트리거**

```bash
kubectl run debug-pod \
  --image=busybox \
  --restart=Never \
  -- sleep 3600
```

이렇게 다섯 개 터미널에서 동시에 모니터링하면 Pod 생성의 전체 과정을 각 레이어에서 관찰할 수 있다.

### 환경 재설정 스크립트

```bash
#!/bin/bash
# reset-dev-env.sh

# 기존 클러스터 삭제
kind delete cluster --name k8s-dev 2>/dev/null

# 임시 파일 정리
rm -f /tmp/pod-capture.pcap
rm -f /tmp/kubelet-syscalls.txt
rm -f /tmp/kube-apiserver.perf

# 새 클러스터 생성
kind create cluster --config kind-multinode.yaml

# kubectl 컨텍스트 설정
kubectl config use-context kind-k8s-dev

# 기본 도구 설치 확인
echo "=== 도구 설치 확인 ==="
which dlv && dlv version | head -1
which strace && strace --version | head -1
which bpftrace && sudo bpftrace --version
which perf && perf --version
which tcpdump && tcpdump --version 2>&1 | head -1

echo "=== 클러스터 상태 ==="
kubectl get nodes -o wide
```

---

이 부록에서 다룬 도구들은 서로 보완적이다. Delve는 Go 코드 레벨, strace는 시스템콜 레벨, bpftrace는 커널 함수 레벨, perf는 CPU 성능 레벨, tcpdump/Wireshark는 네트워크 레벨을 다룬다. 문제를 진단할 때는 상위 레벨(Delve)에서 시작해 하위 레벨(bpftrace, perf)로 내려가는 접근이 효과적이다.
