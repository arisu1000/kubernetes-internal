# 전체 목차 및 진행 상태

> 상태: `TODO` | `WIP` | `DONE`

---

## PART 1: 기반 기술과 아키텍처

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 1 | [Kubernetes 전체 아키텍처 조감](manuscript/part01-foundations/ch01-overview/) | TODO | |
| 2 | [Go 런타임과 Kubernetes](manuscript/part01-foundations/ch02-go-runtime/) | TODO | |
| 3 | [etcd - K8s의 심장](manuscript/part01-foundations/ch03-etcd/) | TODO | |

---

## PART 2: Control Plane 심층 분석

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 4 | [kube-apiserver 완전 분석](manuscript/part02-control-plane/ch04-apiserver/) | TODO | |
| 5 | [kube-scheduler 완전 분석](manuscript/part02-control-plane/ch05-scheduler/) | TODO | |
| 6 | [kube-controller-manager 완전 분석](manuscript/part02-control-plane/ch06-controller-manager/) | TODO | |

---

## PART 3: Data Plane 심층 분석

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 7 | [kubelet 완전 분석](manuscript/part03-data-plane/ch07-kubelet/) | TODO | |
| 8 | [CRI (Container Runtime Interface) 완전 분석](manuscript/part03-data-plane/ch08-cri/) | TODO | |
| 9 | [컨테이너 런타임 심층 분석](manuscript/part03-data-plane/ch09-container-runtime/) | TODO | containerd, runc |
| 10 | [kube-proxy와 서비스 로드밸런싱](manuscript/part03-data-plane/ch10-kube-proxy/) | TODO | |

---

## PART 4: 네트워킹

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 11 | [CNI와 Pod 네트워킹](manuscript/part04-networking/ch11-cni/) | TODO | |
| 12 | [Service Discovery와 DNS](manuscript/part04-networking/ch12-service-discovery/) | TODO | |
| 13 | [TCP/UDP DSR과 고성능 로드밸런싱](manuscript/part04-networking/ch13-tcp-udp-dsr/) | TODO | IPVS DR, XDP DSR |
| 14 | [eBPF와 차세대 K8s 네트워킹](manuscript/part04-networking/ch14-ebpf-networking/) | TODO | Cilium |

---

## PART 5: 스토리지

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 15 | [Kubernetes 볼륨 관리](manuscript/part05-storage/ch15-volume-management/) | TODO | |
| 16 | [CSI 심층 분석](manuscript/part05-storage/ch16-csi/) | TODO | |

---

## PART 6: 보안

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 17 | [인증/인가와 RBAC](manuscript/part06-security/ch17-authn-authz/) | TODO | |
| 18 | [Pod 보안과 런타임 보안](manuscript/part06-security/ch18-pod-security/) | TODO | |

---

## PART 7: 확장성, 관측성, 성능

| # | 제목 | 상태 | 비고 |
|---|------|------|------|
| 19 | [Kubernetes 확장 메커니즘](manuscript/part07-advanced/ch19-extensibility/) | TODO | CRD, Aggregation API |
| 20 | [관측성 - 메트릭/로깅/트레이싱](manuscript/part07-advanced/ch20-observability/) | TODO | |
| 21 | [성능 분석과 튜닝](manuscript/part07-advanced/ch21-performance/) | TODO | |

---

## 부록

| # | 제목 | 상태 |
|---|------|------|
| A | 개발 환경 설정 (kind + Delve + bpftrace) | TODO |
| B | Kubernetes 소스 코드 탐색 가이드 | TODO |
| C | Linux 커널 소스 참조 가이드 | TODO |
| D | Kubernetes 1.35 주요 변경사항 | TODO |
