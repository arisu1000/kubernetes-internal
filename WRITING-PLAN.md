# Kubernetes 내부 동작 완전 분석 - 집필 계획서

> 작성일: 2026-03-23
> 상태: 완료 (21개 챕터 + 4개 부록, 총 613페이지 PDF)

---

## 프로젝트 개요

Kubernetes 1.35 기준으로 내부 동작을 소스 코드 수준에서 분석하는 기술 서적.
단순한 사용법 설명이 아닌, K8s 소스 코드 → Linux 커널 소스 코드까지 연계해서 분석하는
깊이 있는 레퍼런스 북을 목표로 한다.

---

## 책 기본 정보

| 항목 | 내용 |
|------|------|
| **작업 디렉토리** | `/Users/wcjung/book/kubernetes-internal/` |
| **기준 버전** | Kubernetes 1.35 (Timbernetes) |
| **대상 독자** | K8s 운영 경험이 있는 시니어 개발자/SRE/플랫폼 엔지니어 |
| **집필 언어** | 한국어 |
| **다이어그램 도구** | Mermaid (인라인), draw.io/Excalidraw (복잡한 아키텍처) |
| **총 분량** | 약 49,400줄 마크다운, PDF 613페이지 |
| **최종 산출물** | `kubernetes-internals.pdf` (29MB), `kubernetes-internals.html` |

---

## 디렉토리 구조

```
/Users/wcjung/book/kubernetes-internal/
├── WRITING-PLAN.md               # 이 문서
├── README.md
├── OUTLINE.md                    # 전체 목차 및 진행 상태
├── kubernetes-internals.pdf      # 최종 PDF (613페이지)
├── kubernetes-internals.html     # HTML 버전 (브라우저 열람용)
├── diagrams/                     # 다이어그램 소스 파일
│   ├── architecture/
│   ├── apiserver/
│   ├── scheduler/
│   ├── kubelet/
│   ├── networking/
│   ├── storage/
│   └── security/
├── manuscript/
│   ├── part01-foundations/
│   │   ├── ch01-overview/        (266줄)
│   │   ├── ch02-go-runtime/      (2,028줄)
│   │   └── ch03-etcd/            (2,141줄)
│   ├── part02-control-plane/
│   │   ├── ch04-apiserver/       (2,434줄)
│   │   ├── ch05-scheduler/       (2,312줄)
│   │   └── ch06-controller-manager/ (2,207줄)
│   ├── part03-data-plane/
│   │   ├── ch07-kubelet/         (2,299줄)
│   │   ├── ch08-cri/             (2,404줄)
│   │   ├── ch09-container-runtime/ (2,328줄)
│   │   └── ch10-kube-proxy/      (2,170줄)
│   ├── part04-networking/
│   │   ├── ch11-cni/             (2,181줄)
│   │   ├── ch12-service-discovery/ (2,006줄)
│   │   ├── ch13-tcp-udp-dsr/     (1,904줄)
│   │   └── ch14-ebpf-networking/ (3,096줄)
│   ├── part05-storage/
│   │   ├── ch15-volume-management/ (2,326줄)
│   │   └── ch16-csi/             (2,159줄)
│   ├── part06-security/
│   │   ├── ch17-authn-authz/     (2,738줄)
│   │   └── ch18-pod-security/    (2,709줄)
│   ├── part07-advanced/
│   │   ├── ch19-extensibility/   (1,322줄)
│   │   ├── ch20-observability/   (1,309줄)
│   │   └── ch21-performance/     (1,373줄)
│   ├── appendix-a-dev-env.md     (1,524줄)
│   ├── appendix-b-k8s-source-guide.md (1,017줄)
│   ├── appendix-c-linux-kernel-guide.md (1,052줄)
│   └── appendix-d-k8s-135-changes.md (1,323줄)
├── code-examples/
└── references/
    ├── k8s-source-paths.md
    └── linux-kernel-refs.md
```

---

## 전체 목차

### PART 1: 기반 기술과 아키텍처

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 1 | Kubernetes 전체 아키텍처 조감 | `cmd/`, `staging/src/k8s.io/` | - |
| 2 | Go 런타임과 Kubernetes | `client-go/util/workqueue/` | `futex`, `epoll`, `clone` |
| 3 | etcd - K8s의 심장 | `pkg/storage/etcd3/` | `fsync`, `mmap`, `flock` |

### PART 2: Control Plane 심층 분석

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 4 | kube-apiserver 완전 분석 | `staging/src/k8s.io/apiserver/` | `epoll`, `SO_REUSEPORT`, TLS |
| 5 | kube-scheduler 완전 분석 | `pkg/scheduler/framework/` | NUMA, cgroup pressure |
| 6 | kube-controller-manager 완전 분석 | `pkg/controller/` | `clock_gettime`, TCP pool |

### PART 3: Data Plane 심층 분석

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 7 | kubelet 완전 분석 | `pkg/kubelet/` | cgroup v2, `inotify`, `setns` |
| 8 | CRI (Container Runtime Interface) 완전 분석 | `pkg/kubelet/cri/`, CRI protobuf | gRPC, Unix socket, ttrpc |
| 9 | 컨테이너 런타임 심층 분석 | containerd/runc 연계 | `clone`, overlayfs, seccomp |
| 10 | kube-proxy와 서비스 로드밸런싱 | `pkg/proxy/` | Netfilter, conntrack, IPVS |

### PART 4: 네트워킹

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 11 | CNI와 Pod 네트워킹 | CNI 실행 인터페이스 | veth, VXLAN, `ip_forward` |
| 12 | Service Discovery와 DNS | `pkg/registry/core/service/` | `/etc/resolv.conf`, UDP |
| 13 | TCP/UDP DSR과 고성능 로드밸런싱 | `pkg/proxy/ipvs/`, Cilium DSR | IPVS DR 모드, XDP DSR, ECMP |
| 14 | eBPF와 차세대 K8s 네트워킹 | Cilium 통합 | BPF verifier, XDP, TC hook |

### PART 5: 스토리지

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 15 | Kubernetes 볼륨 관리 | `pkg/kubelet/volumemanager/` | `mount()`, bind mount, tmpfs |
| 16 | CSI 심층 분석 | `pkg/volume/csi/` | Block I/O, NFS, iSCSI |

### PART 6: 보안

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 17 | 인증/인가와 RBAC | `staging/src/k8s.io/apiserver/pkg/authentication/` | TLS, `getrandom()` |
| 18 | Pod 보안과 런타임 보안 | `pkg/admission/plugin/policy/pod_security/` | capability, seccomp, LSM |

### PART 7: 확장성, 관측성, 성능

| # | 제목 | 핵심 K8s 소스 | 핵심 Linux 기술 |
|---|------|-------------|----------------|
| 19 | Kubernetes 확장 메커니즘 | `pkg/apiextensions-apiserver/` | - |
| 20 | 관측성 - 메트릭/로깅/트레이싱 | `staging/src/k8s.io/component-base/` | `/proc`, perf_event |
| 21 | 성능 분석과 튜닝 | `pkg/apiserver/` (APF) | sysctl 튜닝, hugepage, NUMA |

### 부록

| # | 제목 |
|---|------|
| A | 개발 환경 설정 (kind + Delve + bpftrace) |
| B | Kubernetes 소스 코드 탐색 가이드 |
| C | Linux 커널 소스 참조 가이드 |
| D | Kubernetes 1.35 주요 변경사항 |

---

## 각 챕터의 표준 구성 형식

각 챕터는 다음 구조를 따른다:

```markdown
# Chapter N: 제목

## 개요
- 이 챕터에서 다루는 내용 요약
- K8s 컴포넌트와 Linux 커널 기술 연결점 설명

## N.X 소주제

### K8s 소스 분석
- 소스 파일 경로 명시
- 핵심 코드 스니펫 인용 및 설명

### Linux 커널 연계
- 대응하는 커널 소스 경로 명시
- syscall/커널 기능 상세 설명

### 다이어그램
\`\`\`mermaid
(흐름도 / 시퀀스 다이어그램 / 상태 전환도)
\`\`\`

## 요약
```

---

## 다이어그램 분류 및 표준

| 다이어그램 유형 | 도구 | 예시 위치 |
|---|---|---|
| 아키텍처 개요도 | Mermaid `graph TD` | Ch1, Ch4, Ch7 |
| 시퀀스 다이어그램 | Mermaid `sequenceDiagram` | Ch4 (API 요청), Ch8 (CRI) |
| 상태 전환도 | Mermaid `stateDiagram-v2` | Ch7 (Pod lifecycle), Ch15 (PV) |
| 플로우차트 | Mermaid `flowchart` | Ch5 (scheduling), Ch17 (authN) |
| 커널 스택 레이어 다이어그램 | draw.io | Ch8, Ch9, Ch12 |

---

## PDF 빌드 방법

마크다운 → HTML → PDF 변환 파이프라인:

```bash
# 1. 전체 챕터를 하나의 마크다운으로 합치기
cat manuscript/part01-foundations/ch01-overview/ch01.md \
    manuscript/part01-foundations/ch02-go-runtime/ch02.md \
    # ... (나머지 챕터) \
    manuscript/appendix-d-k8s-135-changes.md \
    > /tmp/k8s-book-combined.md

# 2. pandoc으로 HTML 변환 (목차, CSS 포함)
pandoc /tmp/k8s-book-combined.md \
  --from markdown --to html5 \
  --standalone --toc --toc-depth=2 --number-sections \
  --metadata title="Kubernetes 내부 동작 완전 분석" \
  --metadata lang="ko" \
  -o /tmp/k8s-book.html

# 3. mermaid.js 삽입 (Python 스크립트로 code block → div 변환)
#    cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js 사용

# 4. Chrome headless로 PDF 생성 (Mermaid 다이어그램 렌더링 포함)
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-sandbox \
  --print-to-pdf="kubernetes-internals.pdf" \
  --print-to-pdf-no-header \
  --virtual-time-budget=10000 \
  "file:///tmp/k8s-book-mermaid.html"
```

### 필요 도구

| 도구 | 설치 방법 | 용도 |
|------|----------|------|
| pandoc | `brew install pandoc` | 마크다운 → HTML 변환 |
| Google Chrome | 기설치 | HTML → PDF 변환 (Mermaid 렌더링) |

---

## 검증 방법

- Mermaid 다이어그램 문법 검증: [mermaid.live](https://mermaid.live)
- K8s 소스 코드 경로: `kubernetes/kubernetes` GitHub repo `v1.35.0` 태그 기준
- Linux 커널 소스 경로: kernel.org v6.x 소스 기준

---

## 주요 참고 소스

| 소스 | 경로/URL |
|------|---------|
| Kubernetes 소스 | `github.com/kubernetes/kubernetes` (tag: v1.35.0) |
| client-go | `github.com/kubernetes/client-go` |
| etcd | `github.com/etcd-io/etcd` |
| containerd | `github.com/containerd/containerd` |
| runc | `github.com/opencontainers/runc` |
| Cilium | `github.com/cilium/cilium` |
| Linux 커널 | `github.com/torvalds/linux` (v6.x) |
| K8s 소스 경로 매핑 | `references/k8s-source-paths.md` |
| Linux 커널 참조 | `references/linux-kernel-refs.md` |
