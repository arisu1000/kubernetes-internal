# Linux 커널 소스 참조

> 기준: Linux Kernel 6.x (torvalds/linux)
> GitHub: https://github.com/torvalds/linux

## 프로세스/스레드/Namespace

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| `fork()`, `clone()`, `unshare()` | `kernel/fork.c` | `clone3()`, `unshare()` |
| PID Namespace | `kernel/pid_namespace.c` | `clone(CLONE_NEWPID)` |
| Network Namespace | `net/core/net_namespace.c` | `clone(CLONE_NEWNET)` |
| Mount Namespace | `fs/namespace.c` | `clone(CLONE_NEWNS)` |
| UTS Namespace | `kernel/utsname.c` | `clone(CLONE_NEWUTS)` |
| User Namespace | `kernel/user_namespace.c` | `clone(CLONE_NEWUSER)` |
| IPC Namespace | `ipc/namespace.c` | `clone(CLONE_NEWIPC)` |
| `setns()` - Namespace 전환 | `kernel/nsproxy.c` | `setns()` |

## cgroup v2

| 기능 | 커널 소스 경로 |
|------|--------------|
| cgroup 코어 | `kernel/cgroup/cgroup.c` |
| cgroup 통계 | `kernel/cgroup/rstat.c` |
| CPU 컨트롤러 | `kernel/sched/ext.c`, `kernel/cgroup/cpuset.c` |
| Memory 컨트롤러 | `mm/memcontrol.c` |
| I/O 컨트롤러 | `block/blk-cgroup.c` |
| PSI (Pressure Stall) | `kernel/sched/psi.c` |

## 파일시스템

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| VFS 레이어 | `fs/namei.c`, `fs/vfs.c` | `mount()`, `open()` |
| OverlayFS | `fs/overlayfs/` | |
| tmpfs | `mm/shmem.c` | |
| Bind Mount | `fs/namespace.c` | `mount(MS_BIND)` |
| Mount Propagation | `fs/namespace.c` | `mount(MS_SHARED/SLAVE/PRIVATE)` |
| inotify | `fs/notify/inotify/` | `inotify_init()`, `inotify_add_watch()` |
| `pivot_root()` | `fs/namespace.c` | `pivot_root()` |
| `fsync()`, `fdatasync()` | `fs/sync.c` | `fsync()`, `fdatasync()` |

## 네트워킹

| 기능 | 커널 소스 경로 |
|------|--------------|
| Netfilter 코어 | `net/netfilter/` |
| Netfilter hook | `net/netfilter/core.c` |
| conntrack | `net/netfilter/nf_conntrack_core.c` |
| NAT | `net/netfilter/nf_nat_core.c` |
| iptables | `net/ipv4/netfilter/` |
| nftables | `net/netfilter/nf_tables_core.c` |
| IPVS | `net/netfilter/ipvs/` |
| IPVS DR 모드 | `net/netfilter/ipvs/ip_vs_xmit.c` |
| veth 드라이버 | `drivers/net/veth.c` |
| VXLAN | `drivers/net/vxlan.c` |
| TC (Traffic Control) | `net/sched/` |
| XDP | `net/core/dev.c` |
| TCP/IP 스택 | `net/ipv4/tcp.c`, `net/ipv4/udp.c` |
| IP 라우팅 | `net/ipv4/route.c`, `net/ipv4/fib_trie.c` |
| netlink | `net/netlink/` |

## eBPF

| 기능 | 커널 소스 경로 |
|------|--------------|
| BPF 코어 | `kernel/bpf/core.c` |
| BPF Verifier | `kernel/bpf/verifier.c` |
| BPF syscall | `kernel/bpf/syscall.c` |
| BPF 맵 | `kernel/bpf/hashtab.c`, `kernel/bpf/arraymap.c` |
| BPF JIT (x86) | `arch/x86/net/bpf_jit_comp.c` |
| 소켓 필터 | `net/core/filter.c` |
| BPF 헤더 | `include/linux/bpf.h`, `include/uapi/linux/bpf.h` |

## 보안

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| Linux Capability | `kernel/capability.c` | `capget()`, `capset()` |
| Seccomp | `kernel/seccomp.c` | `prctl(PR_SET_SECCOMP)` |
| LSM 인터페이스 | `security/security.c` | |
| AppArmor | `security/apparmor/` | |
| SELinux | `security/selinux/` | |
| Landlock | `security/landlock/` | |

## 메모리 관리

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| `mmap()` | `mm/mmap.c` | `mmap()` |
| `mprotect()` | `mm/mprotect.c` | `mprotect()` |
| OOM Killer | `mm/oom_kill.c` | |
| Hugepage | `mm/hugetlb.c` | |
| Transparent Hugepage | `mm/khugepaged.c` | |
| MADV_FREE, MADV_DONTNEED | `mm/madvise.c` | `madvise()` |

## 스케줄러

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| CPU 스케줄러 코어 | `kernel/sched/core.c` | |
| CFS 스케줄러 | `kernel/sched/fair.c` | |
| CPU Affinity | `kernel/sched/core.c` | `sched_setaffinity()` |
| NUMA 밸런싱 | `kernel/sched/numa.c` | |

## 동기화

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| futex | `kernel/futex/` | `futex()` |
| epoll | `fs/eventpoll.c` | `epoll_create()`, `epoll_wait()` |
| eventfd | `fs/eventfd.c` | `eventfd()` |
| signalfd | `fs/signalfd.c` | `signalfd()` |

## 암호화 / 난수

| 기능 | 커널 소스 경로 | 관련 syscall |
|------|--------------|-------------|
| 난수 생성 | `drivers/char/random.c` | `getrandom()` |
| Crypto API | `crypto/` | |
