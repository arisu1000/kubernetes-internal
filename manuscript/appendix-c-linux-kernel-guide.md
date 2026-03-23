# 부록 C: Linux 커널 소스 참조 가이드

Kubernetes의 많은 기능은 Linux 커널이 제공하는 기능을 추상화하거나 활용한다. cgroup, namespace, OverlayFS, eBPF, netfilter 등의 구현을 이해하려면 커널 소스 코드를 직접 읽어야 한다. 이 부록은 커널 소스 환경 구성부터 Kubernetes와 관련된 주요 커널 파일 목록, 그리고 커널 함수를 추적하는 방법까지 정리한다.

---

## C.1 커널 소스 준비

### linux/linux 저장소 클론

Linux 커널 소스는 Linus Torvalds의 공식 저장소와 커널.org의 미러에서 제공된다:

```bash
# 공식 저장소 클론 (약 3~4GB, 전체 히스토리 포함)
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux

# GitHub 미러 (속도가 더 빠를 수 있음)
git clone https://github.com/torvalds/linux.git
cd linux
```

**shallow clone으로 빠르게 받기:**

```bash
# 최신 커밋만 (히스토리 없이)
git clone --depth=1 https://github.com/torvalds/linux.git

# 특정 브랜치만
git clone --depth=1 --branch=v6.8 \
  https://github.com/torvalds/linux.git
```

### 특정 버전 태그 체크아웃

Linux 커널 버전과 Kubernetes 노드에서 실행 중인 커널 버전을 일치시켜야 한다:

```bash
# 현재 노드의 커널 버전 확인
uname -r
# 6.8.0-47-generic

# 태그 목록 확인
git tag -l "v6.8*"
# v6.8
# v6.8-rc1
# ...

# v6.8 체크아웃
git checkout v6.8

# 작업 브랜치 생성
git checkout -b study/v6.8
```

**stable 커널 (LTS 버전) 체크아웃:**

프로덕션 시스템은 LTS 커널(long-term support)을 주로 사용한다:

```bash
# stable 커널 저장소 (LTS 버전들 포함)
git clone https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
cd linux

# LTS 브랜치 목록
git branch -r | grep "linux-6\."
# origin/linux-6.6.y  ← LTS
# origin/linux-6.1.y  ← LTS
# origin/linux-5.15.y ← LTS

git checkout linux-6.6.y
```

### kernel.org에서 소스 다운로드

git 없이 특정 버전 소스를 직접 다운로드하는 방법:

```bash
# 압축 아카이브 다운로드
KERNEL_VERSION="6.8"
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${KERNEL_VERSION}.tar.xz
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${KERNEL_VERSION}.tar.sign

# 검증 (GPG 서명)
xz -d linux-${KERNEL_VERSION}.tar.xz
gpg --verify linux-${KERNEL_VERSION}.tar.sign

# 압축 해제
tar xf linux-${KERNEL_VERSION}.tar
cd linux-${KERNEL_VERSION}
```

### 소스 코드 탐색 도구 설정

**cscope 인덱스 생성 (C 코드 탐색):**

```bash
# 커널 소스에서 cscope 데이터베이스 생성
# (시간이 오래 걸림 - 수십 분)
make cscope

# cscope 실행
cscope -d

# vim에서 cscope 사용
vim -t vfs_read   # vfs_read 함수로 바로 이동
```

**ctags 인덱스 생성:**

```bash
make tags

# vim에서 사용
vim
:tag ovl_copy_up
```

**VS Code에서 커널 소스 탐색:**

```json
// .vscode/c_cpp_properties.json
{
  "configurations": [
    {
      "name": "Linux Kernel",
      "includePath": [
        "${workspaceFolder}/**",
        "${workspaceFolder}/include",
        "${workspaceFolder}/arch/x86/include",
        "${workspaceFolder}/include/generated"
      ],
      "defines": [
        "__KERNEL__",
        "CONFIG_X86_64"
      ],
      "compilerPath": "/usr/bin/gcc",
      "cStandard": "gnu11"
    }
  ]
}
```

**bear를 이용한 compile_commands.json 생성 (clangd 지원):**

```bash
# bear 설치
sudo apt-get install bear

# 빌드하면서 compile_commands.json 생성
bear -- make -j$(nproc)

# clangd가 이 파일을 이용해 정확한 심볼 분석 수행
```

---

## C.2 빌드 및 디버깅 환경

### 커널 빌드 기본

커널을 직접 빌드하면 커스텀 설정, 디버그 심볼, 특정 기능 추가/제거가 가능하다.

**의존성 설치:**

```bash
# Ubuntu/Debian
sudo apt-get install -y \
  build-essential \
  libncurses-dev \
  bison \
  flex \
  libssl-dev \
  libelf-dev \
  bc \
  dwarves \
  pahole \
  python3

# RHEL/CentOS/Fedora
sudo yum groupinstall "Development Tools"
sudo yum install ncurses-devel bison flex openssl-devel elfutils-libelf-devel bc
```

**설정 메뉴 (menuconfig):**

```bash
# 현재 커널 설정으로 시작
cp /boot/config-$(uname -r) .config
make olddefconfig  # 새 옵션을 기본값으로 설정

# TUI 설정 메뉴
make menuconfig

# 또는 그래픽 메뉴
make xconfig   # Qt 기반
make gconfig   # GTK 기반
```

menuconfig 주요 탐색:
- 화살표키: 이동
- Space: 토글 (y/n/m - 내장/제외/모듈)
- `/`: 옵션 검색
- `?`: 도움말

**빌드 실행:**

```bash
# CPU 코어 수에 맞게 병렬 빌드
make -j$(nproc)

# 특정 서브시스템만 빌드 (예: 네트워킹)
make M=net/

# bzImage만 빌드 (커널 이미지)
make bzImage -j$(nproc)

# 모듈만 빌드
make modules -j$(nproc)

# 빌드 시간 측정
time make -j$(nproc)
```

**디버그 빌드 설정:**

```bash
# menuconfig에서 설정하거나 직접 수정
scripts/config --enable CONFIG_DEBUG_INFO
scripts/config --enable CONFIG_DEBUG_KERNEL
scripts/config --enable CONFIG_KGDB
scripts/config --enable CONFIG_KGDB_KDB
scripts/config --disable CONFIG_RANDOMIZE_BASE  # KASLR 비활성화 (디버깅 편의)
scripts/config --enable CONFIG_DEBUG_INFO_DWARF5

make olddefconfig
make -j$(nproc)
```

### QEMU + GDB로 커널 디버깅

QEMU 가상 머신에서 커널을 실행하고 GDB로 원격 디버깅하는 방법이다. 커널 패닉이나 드라이버 버그를 재현할 때 유용하다.

**최소 루트 파일시스템 생성 (initramfs):**

```bash
# busybox로 최소 파일시스템 생성
mkdir -p /tmp/initramfs/{bin,dev,etc,lib,lib64,proc,sys,tmp}

# busybox 복사
cp $(which busybox) /tmp/initramfs/bin/
cd /tmp/initramfs/bin
./busybox --install .

# init 스크립트 생성
cat > /tmp/initramfs/init << 'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
echo "Kernel loaded successfully!"
exec /bin/sh
EOF
chmod +x /tmp/initramfs/init

# cpio로 압축
cd /tmp/initramfs
find . | cpio -H newc -o | gzip > /tmp/initramfs.cpio.gz
```

**더 간단한 방법: debootstrap으로 Debian 루트 파일시스템:**

```bash
# Debian 기반 최소 시스템 생성
sudo debootstrap --arch=amd64 bookworm /tmp/debian-rootfs
sudo chroot /tmp/debian-rootfs passwd root  # root 비밀번호 설정
```

**QEMU 실행:**

```bash
# 방법 1: initramfs 사용
qemu-system-x86_64 \
  -kernel linux/arch/x86/boot/bzImage \
  -initrd /tmp/initramfs.cpio.gz \
  -append "console=ttyS0 nokaslr" \
  -nographic \
  -m 2G \
  -s -S  # -s: gdb 서버 :1234 포트 대기, -S: 시작 즉시 중단

# 방법 2: 디스크 이미지 사용
qemu-system-x86_64 \
  -kernel linux/arch/x86/boot/bzImage \
  -hda /tmp/debian.img \
  -append "root=/dev/sda rw console=ttyS0 nokaslr" \
  -nographic \
  -m 4G \
  -s -S
```

**GDB로 연결:**

```bash
# 다른 터미널에서
gdb linux/vmlinux

(gdb) target remote :1234
(gdb) break start_kernel     # 커널 시작점에 브레이크포인트
(gdb) continue

# 특정 함수에 브레이크포인트
(gdb) break ovl_copy_up
(gdb) break mem_cgroup_charge
(gdb) break __alloc_pages

# 실행 재개
(gdb) continue

# 소스 코드 보기
(gdb) list
(gdb) print current->comm    # 현재 프로세스 이름
```

**GDB 스크립트 (커널 전용 헬퍼):**

```bash
# linux-gdb helpers 로드
echo "add-auto-load-safe-path /path/to/linux" >> ~/.gdbinit

# vmlinux에 scripts/gdb 포함
(gdb) source linux/scripts/gdb/vmlinux-gdb.py

# 편리한 커맨드 사용
(gdb) lx-ps         # 프로세스 목록
(gdb) lx-version    # 커널 버전
(gdb) lx-dmesg      # 커널 메시지
(gdb) apropos lx-   # 모든 lx 커맨드 목록
```

### `kgdb`와 `kdb`

실제 하드웨어나 VM에서 실행 중인 커널을 디버깅하는 방법이다.

**kgdb 설정 (시리얼 기반):**

```bash
# 커널 부팅 파라미터에 추가 (GRUB에서)
kgdboc=ttyS0,115200 kgdbwait

# 또는 런타임에 설정
echo "ttyS0,115200" > /sys/module/kgdboc/parameters/kgdboc

# 강제로 디버거 진입
echo g > /proc/sysrq-trigger
```

**kdb (로컬 디버거):**

kdb는 원격 연결 없이 시스템 콘솔에서 직접 사용하는 디버거다:

```bash
# 커널 파라미터
kgdboc=kbd,ttyS0

# SysRq로 kdb 진입
echo g > /proc/sysrq-trigger

# kdb 명령어
kdb> ps          # 프로세스 목록
kdb> bt          # 현재 스택 트레이스
kdb> bp ovl_copy_up   # 브레이크포인트
kdb> go          # 실행 재개
kdb> md <addr> 16     # 메모리 덤프
```

---

## C.3 이 책에서 참조된 커널 소스 파일 목록

이 책의 각 챕터에서 언급된 주요 커널 소스 파일을 정리한다. 관련 코드를 직접 확인하고 싶을 때 참조하라.

### cgroup 관련 (3장, 8장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `kernel/cgroup/cgroup.c` | cgroup 코어 구현, cgroup 생성/삭제 | 3장, 8장 |
| `kernel/cgroup/cgroup-v2.c` | cgroup v2 전용 구현 | 8장 |
| `mm/memcontrol.c` | memory cgroup 컨트롤러 | 8장 |
| `kernel/cgroup/cpuset.c` | cpuset cgroup 컨트롤러 | 8장 |
| `block/blk-cgroup.c` | blkio cgroup 컨트롤러 | 8장 |
| `include/linux/cgroup.h` | cgroup 헤더, 주요 구조체 | 3장 |
| `include/linux/cgroup-defs.h` | `cgroup`, `css_set` 구조체 정의 | 3장 |
| `kernel/cgroup/namespace.c` | cgroup namespace 구현 | 3장 |

### namespace 관련 (3장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `kernel/nsproxy.c` | namespace proxy, namespace 전환 | 3장 |
| `include/linux/nsproxy.h` | `nsproxy` 구조체 정의 | 3장 |
| `kernel/pid_namespace.c` | PID namespace | 3장 |
| `net/core/net_namespace.c` | Network namespace 코어 | 3장 |
| `fs/namespace.c` | Mount namespace, `clone(CLONE_NEWNS)` | 3장 |
| `ipc/namespace.c` | IPC namespace | 3장 |
| `kernel/utsname.c` | UTS namespace (hostname) | 3장 |
| `kernel/user_namespace.c` | User namespace | 3장 |
| `include/linux/ns_common.h` | namespace 공통 헤더 | 3장 |

### OverlayFS 관련 (9장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `fs/overlayfs/super.c` | OverlayFS 마운트, 초기화 | 9장 |
| `fs/overlayfs/inode.c` | inode 작업 (getattr, setattr 등) | 9장 |
| `fs/overlayfs/dir.c` | 디렉토리 작업 (mkdir, unlink 등) | 9장 |
| `fs/overlayfs/file.c` | 파일 작업 (read, write, mmap) | 9장 |
| `fs/overlayfs/copy_up.c` | Copy-on-Write 복사 구현 (`ovl_copy_up`) | 9장 |
| `fs/overlayfs/util.c` | OverlayFS 유틸리티 함수 | 9장 |
| `fs/overlayfs/namei.c` | 경로명 해석 (lookup) | 9장 |
| `fs/overlayfs/overlayfs.h` | OverlayFS 내부 헤더 | 9장 |
| `include/uapi/linux/fuse.h` | FUSE 프로토콜 (참조 비교용) | 9장 |

### 네트워킹 관련 (10장, 11장, 12장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `net/core/dev.c` | 네트워크 디바이스 코어, `dev_queue_xmit()` | 10장 |
| `net/core/skbuff.c` | sk_buff (패킷 버퍼) 관리 | 10장 |
| `drivers/net/veth.c` | veth pair 구현 | 10장 |
| `drivers/net/tun.c` | TUN/TAP 디바이스 | 10장 |
| `net/bridge/br_main.c` | Linux bridge 코어 | 10장 |
| `net/ipv4/ip_forward.c` | IP 포워딩 | 10장, 11장 |
| `net/ipv4/netfilter/ip_tables.c` | iptables 코어 | 11장 |
| `net/netfilter/nf_tables_core.c` | nftables 코어 | 11장 |
| `net/netfilter/ipvs/ip_vs_core.c` | IPVS (IP Virtual Server) | 11장 |
| `net/ipv4/udp_tunnel.c` | UDP 터널링 기반 | 12장 |
| `drivers/net/vxlan.c` | VXLAN 구현 | 12장 |
| `net/ipv4/ip_gre.c` | GRE 터널 | 12장 |
| `net/sched/sch_generic.c` | 트래픽 스케줄러 | 10장 |
| `include/linux/skbuff.h` | sk_buff 구조체 정의 | 10장 |
| `include/uapi/linux/if_tun.h` | TUN/TAP IOCTL 상수 | 10장 |

### eBPF 관련 (13장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `kernel/bpf/core.c` | BPF 인터프리터/JIT 코어 | 13장 |
| `kernel/bpf/syscall.c` | `bpf()` 시스템콜 구현 | 13장 |
| `kernel/bpf/verifier.c` | BPF 프로그램 검증기 | 13장 |
| `kernel/bpf/map_in_map.c` | BPF map-in-map | 13장 |
| `net/core/filter.c` | BPF 네트워크 필터 (XDP, TC 등) | 13장 |
| `kernel/bpf/cgroup.c` | cgroup BPF hooks | 13장 |
| `include/linux/bpf.h` | BPF 주요 헤더 | 13장 |
| `include/uapi/linux/bpf.h` | BPF 사용자 공간 인터페이스 | 13장 |
| `arch/x86/net/bpf_jit_comp.c` | x86-64 BPF JIT 컴파일러 | 13장 |

### 보안 관련 (14장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `kernel/seccomp.c` | seccomp 시스템콜 필터링 | 14장 |
| `security/apparmor/` | AppArmor LSM | 14장 |
| `security/selinux/` | SELinux LSM | 14장 |
| `security/security.c` | LSM (Linux Security Module) 코어 | 14장 |
| `include/uapi/linux/seccomp.h` | seccomp UAPI | 14장 |
| `include/linux/capability.h` | Linux capabilities | 14장 |
| `kernel/capability.c` | capabilities 구현 | 14장 |

### 메모리 관리 관련 (8장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `mm/memcontrol.c` | 메모리 cgroup, OOM 처리 | 8장 |
| `mm/oom_kill.c` | OOM Killer | 8장 |
| `mm/page_alloc.c` | 페이지 할당자 | 8장 |
| `mm/vmscan.c` | 메모리 회수 (kswapd) | 8장 |
| `include/linux/memcontrol.h` | 메모리 cgroup 헤더 | 8장 |

### 스토리지/파일시스템 관련 (9장)

| 파일 경로 | 관련 기능 | 참조 챕터 |
|-----------|-----------|-----------|
| `fs/ext4/super.c` | ext4 파일시스템 | 9장 |
| `fs/nfs/` | NFS 클라이언트 | 9장 |
| `drivers/md/dm-thin.c` | Device Mapper thin provisioning | 9장 |
| `block/blk-mq.c` | Multi-Queue 블록 레이어 | 9장 |
| `include/linux/fs.h` | `inode`, `dentry`, `file` 구조체 | 9장 |
| `include/linux/dcache.h` | dentry cache | 9장 |

---

## C.4 주요 커널 컴파일 옵션

Kubernetes 노드가 제대로 동작하려면 커널에 특정 기능이 포함되어 있어야 한다. 현재 커널의 설정을 확인하는 방법:

```bash
# 현재 실행 중인 커널 설정 확인
cat /boot/config-$(uname -r) | grep CONFIG_CGROUPS
# 또는
zcat /proc/config.gz | grep CONFIG_CGROUPS  # 일부 배포판
```

### cgroup 관련 옵션

```bash
# cgroup 코어 (필수)
CONFIG_CGROUPS=y
CONFIG_CGROUP_SCHED=y

# cgroup v2 (Kubernetes 1.25+ 권장)
CONFIG_CGROUP_BPF=y

# 리소스 컨트롤러
CONFIG_MEMCG=y              # memory cgroup
CONFIG_MEMCG_SWAP=y         # swap memory 제한
CONFIG_BLK_CGROUP=y         # blkio cgroup
CONFIG_CGROUP_CPUACCT=y     # CPU 사용량 계정
CONFIG_CPU_SHARES=y         # CPU shares (cgroup v1)
CONFIG_CGROUP_HUGETLB=y     # hugepage 제한
CONFIG_CGROUP_PERF=y        # perf_event cgroup
CONFIG_CGROUP_PIDS=y        # PID 제한 (중요!)
CONFIG_CGROUP_RDMA=y        # RDMA cgroup
CONFIG_CGROUP_FREEZER=y     # 프로세스 일시 중단

# 확인 스크립트
for opt in CGROUPS MEMCG MEMCG_SWAP BLK_CGROUP CGROUP_PIDS; do
  val=$(cat /boot/config-$(uname -r) 2>/dev/null | grep "^CONFIG_${opt}=" | cut -d= -f2)
  echo "CONFIG_${opt}=${val:-NOT SET}"
done
```

### namespace 관련 옵션

```bash
CONFIG_NAMESPACES=y         # namespace 코어 (필수)
CONFIG_UTS_NS=y             # UTS namespace
CONFIG_IPC_NS=y             # IPC namespace
CONFIG_PID_NS=y             # PID namespace
CONFIG_USER_NS=y            # User namespace (rootless 컨테이너)
CONFIG_NET_NS=y             # Network namespace
CONFIG_CHECKPOINT_RESTORE=y # CRIU 지원 (선택)
```

### OverlayFS 관련 옵션

```bash
CONFIG_OVERLAY_FS=y         # OverlayFS (필수, 컨테이너 기본 스토리지)
# 또는 모듈로
CONFIG_OVERLAY_FS=m

# OverlayFS 옵션
CONFIG_OVERLAY_FS_REDIRECT_DIR=y      # 디렉토리 이동 최적화
CONFIG_OVERLAY_FS_INDEX=y             # inode 인덱싱 (NFS 상위 레이어 지원)
CONFIG_OVERLAY_FS_XINO_AUTO=y         # xino 자동 설정
CONFIG_OVERLAY_FS_METACOPY=y          # 메타데이터만 copy_up

# 확인
cat /boot/config-$(uname -r) | grep OVERLAY
```

### VXLAN/터널링 관련 옵션

```bash
CONFIG_VXLAN=y              # VXLAN 오버레이 네트워크 (Flannel, Calico 등)
CONFIG_GENEVE=y             # Geneve 터널 (일부 CNI)
CONFIG_GRE=y                # GRE 터널
CONFIG_NET_IPGRE=y          # IP-over-GRE
CONFIG_IP_TUNNEL=y          # IP 터널 코어
CONFIG_TUN=y                # TUN/TAP 디바이스 (대부분 CNI)
CONFIG_DUMMY=y              # Dummy 네트워크 인터페이스
CONFIG_BRIDGE=y             # Linux bridge
CONFIG_BRIDGE_NETFILTER=y   # bridge에서 iptables 동작
CONFIG_MACVLAN=y            # MACVLAN
CONFIG_IPVLAN=y             # IPVLAN
CONFIG_VETH=y               # veth pair (필수)
```

### eBPF 관련 옵션

```bash
# eBPF 코어
CONFIG_BPF=y                # BPF 코어 (필수)
CONFIG_BPF_SYSCALL=y        # bpf() 시스템콜 (필수)
CONFIG_BPF_JIT=y            # JIT 컴파일러 (성능 필수)
CONFIG_BPF_JIT_ALWAYS_ON=y  # JIT 강제 활성화 (보안)

# 네트워킹 eBPF
CONFIG_BPF_STREAM_PARSER=y  # TCP BPF 스트림 파서
CONFIG_SOCK_CGROUP_DATA=y   # cgroup-aware 소켓

# XDP (eXpress Data Path)
CONFIG_XDP_SOCKETS=y
CONFIG_NET_ACT_BPF=y        # TC BPF action
CONFIG_NET_CLS_BPF=y        # TC BPF classifier

# BTF (BPF Type Format, CO-RE 필수)
CONFIG_DEBUG_INFO_BTF=y

# kprobes
CONFIG_KPROBES=y
CONFIG_KPROBE_EVENTS=y

# 전체 확인
cat /boot/config-$(uname -r) | grep -E "^CONFIG_BPF"
```

**BTF 존재 확인 (Cilium, bpftrace 필수):**

```bash
# BTF vmlinux 파일 확인
ls /sys/kernel/btf/vmlinux
# 또는
ls /boot/vmlinux-$(uname -r)
bpftool btf dump file /sys/kernel/btf/vmlinux | head -5
```

### netfilter/iptables/IPVS 관련 옵션

```bash
# Netfilter 코어
CONFIG_NETFILTER=y
CONFIG_NETFILTER_ADVANCED=y
CONFIG_NETFILTER_NETLINK=y

# iptables
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y          # NAT (MASQUERADE, DNAT 등)
CONFIG_IP_NF_MANGLE=y
CONFIG_NETFILTER_XT_MARK=y
CONFIG_NETFILTER_XT_SET=y   # ipset 지원

# nftables (Kubernetes 1.35 Beta)
CONFIG_NF_TABLES=y
CONFIG_NF_TABLES_INET=y
CONFIG_NFT_NAT=y
CONFIG_NFT_MASQ=y

# IPVS (kube-proxy IPVS 모드)
CONFIG_IP_VS=y              # IPVS 코어 (또는 모듈)
CONFIG_IP_VS_RR=y           # Round-Robin 스케줄러
CONFIG_IP_VS_WRR=y          # Weighted Round-Robin
CONFIG_IP_VS_NFCT=y         # conntrack 통합
CONFIG_IP_VS_PROTO_TCP=y
CONFIG_IP_VS_PROTO_UDP=y
```

### seccomp 관련 옵션

```bash
CONFIG_SECCOMP=y            # seccomp 기본 기능 (필수)
CONFIG_SECCOMP_FILTER=y     # BPF 기반 seccomp 필터 (필수)

# 확인
grep "^CONFIG_SECCOMP" /boot/config-$(uname -r)
```

### Kubernetes 요구 커널 옵션 전체 검증 스크립트

```bash
#!/bin/bash
# check-k8s-kernel.sh
# Kubernetes 노드에 필요한 커널 옵션 검증

KCONFIG="/boot/config-$(uname -r)"
ERRORS=0

check_option() {
    local opt=$1
    local required=${2:-y}
    local val=$(grep "^CONFIG_${opt}=" "$KCONFIG" 2>/dev/null | cut -d= -f2)

    if [ "$val" = "$required" ] || [ "$val" = "m" ]; then
        echo "[OK] CONFIG_${opt}=${val}"
    else
        echo "[MISS] CONFIG_${opt} (found: ${val:-not set}, required: ${required})"
        ERRORS=$((ERRORS+1))
    fi
}

echo "=== cgroup ==="
check_option CGROUPS
check_option MEMCG
check_option CGROUP_PIDS
check_option CGROUP_SCHED

echo ""
echo "=== namespace ==="
check_option NAMESPACES
check_option NET_NS
check_option PID_NS
check_option USER_NS

echo ""
echo "=== 네트워크 ==="
check_option VETH
check_option BRIDGE
check_option IP_NF_NAT
check_option IP_VS

echo ""
echo "=== eBPF ==="
check_option BPF
check_option BPF_SYSCALL
check_option BPF_JIT

echo ""
echo "=== 스토리지 ==="
check_option OVERLAY_FS

echo ""
echo "=== 보안 ==="
check_option SECCOMP
check_option SECCOMP_FILTER

echo ""
echo "총 누락 옵션: $ERRORS 개"
```

---

## C.5 ftrace를 이용한 커널 함수 추적

ftrace는 Linux 커널에 내장된 추적 프레임워크다. bpftrace보다 설정이 복잡하지만 커널 빌드 없이 대부분의 시스템에서 사용할 수 있으며, 함수 호출 그래프를 시각적으로 확인할 수 있다.

### tracefs 마운트

```bash
# tracefs 마운트 확인
ls /sys/kernel/tracing/
# 마운트되어 있지 않다면:
sudo mount -t tracefs nodev /sys/kernel/tracing

# 또는 debugfs 통해 접근 (구버전 방식)
sudo mount -t debugfs nodev /sys/kernel/debug
ls /sys/kernel/debug/tracing/

# tracefs 주요 파일
ls /sys/kernel/tracing/
# available_tracers      # 사용 가능한 tracer 목록
# current_tracer         # 현재 활성화된 tracer
# available_filter_functions  # 필터 가능한 함수 목록
# set_ftrace_filter      # 추적할 함수 필터
# set_ftrace_pid         # 특정 PID만 추적
# trace                  # 추적 결과 읽기
# tracing_on             # 추적 활성화/비활성화
```

### 사용 가능한 tracer 목록

```bash
cat /sys/kernel/tracing/available_tracers
# blk function_graph wakeup_dl wakeup_rt wakeup function nop
```

주요 tracer:
- `function`: 함수 호출만 기록 (이름 + 타임스탬프)
- `function_graph`: 함수 진입/반환과 실행 시간 기록 (들여쓰기로 그래프 표현)
- `nop`: tracer 비활성화 (기본값)
- `wakeup`: 태스크 웨이크업 레이턴시 측정

### function_graph tracer 기본 사용법

```bash
# 1. function_graph tracer 활성화
echo function_graph > /sys/kernel/tracing/current_tracer

# 2. 추적 함수 필터 설정
echo ovl_copy_up > /sys/kernel/tracing/set_graph_function

# 3. 추적 시작
echo 1 > /sys/kernel/tracing/tracing_on

# 4. 이벤트 발생 (다른 터미널에서 컨테이너 파일 수정)
docker exec my-container touch /tmp/test-file

# 5. 추적 중단
echo 0 > /sys/kernel/tracing/tracing_on

# 6. 결과 확인
cat /sys/kernel/tracing/trace
```

**출력 예시:**

```
# tracer: function_graph
#
# CPU  DURATION                  FUNCTION CALLS
# |     |   |                     |   |   |   |
 0)               |  ovl_copy_up() {
 0)               |    ovl_copy_up_start() {
 0)               |      ovl_do_getattr() {
 0)   0.123 us    |        security_inode_getattr();
 0)   0.456 us    |      }
 0)               |      ovl_copy_up_data() {
 0)   1.234 us    |        vfs_read();
 0)   2.345 us    |        vfs_write();
 0)   5.678 us    |      }
 0)   8.901 us    |    }
 0) + 15.234 us   |  }
```

실행 시간 기호:
- `+`: 10μs 이상
- `!`: 100μs 이상
- `#`: 1000μs(1ms) 이상

### 필터 설정: available_filter_functions

모든 함수를 추적하면 성능 영향이 크다. 필터로 대상을 좁힌다:

```bash
# 사용 가능한 함수 목록에서 검색
grep "ovl_" /sys/kernel/tracing/available_filter_functions
# ovl_copy_up
# ovl_copy_up_start
# ovl_copy_up_data
# ovl_open
# ovl_read_iter
# ...

# 특정 함수만 추적
echo ovl_copy_up > /sys/kernel/tracing/set_ftrace_filter

# 패턴으로 여러 함수 추적
echo "ovl_*" > /sys/kernel/tracing/set_ftrace_filter

# 현재 필터 확인
cat /sys/kernel/tracing/set_ftrace_filter

# 필터 추가 (기존 필터에 추가)
echo "mem_cgroup_charge" >> /sys/kernel/tracing/set_ftrace_filter

# 모든 필터 초기화 (모든 함수 추적)
echo > /sys/kernel/tracing/set_ftrace_filter
```

### 특정 PID 추적

특정 프로세스의 커널 함수 호출만 추적한다:

```bash
# containerd의 PID를 추적
CONTAINERD_PID=$(pgrep containerd | head -1)
echo $CONTAINERD_PID > /sys/kernel/tracing/set_ftrace_pid

# 추적 설정
echo function_graph > /sys/kernel/tracing/current_tracer
echo "veth_newlink ovl_copy_up rtnl_newlink" > /sys/kernel/tracing/set_graph_function
echo 1 > /sys/kernel/tracing/tracing_on

# Pod 생성 트리거 후 결과 확인
kubectl run test --image=busybox --restart=Never -- sleep 60
sleep 5
echo 0 > /sys/kernel/tracing/tracing_on
cat /sys/kernel/tracing/trace | head -200
```

### 실전 예시: OverlayFS copy_up 추적

컨테이너가 읽기 전용 레이어의 파일을 수정할 때 일어나는 copy_up을 추적한다:

```bash
#!/bin/bash
# trace-overlayfs.sh

TRACE_DIR="/sys/kernel/tracing"

# 초기화
echo nop > $TRACE_DIR/current_tracer
echo > $TRACE_DIR/set_ftrace_filter
echo > $TRACE_DIR/set_ftrace_pid
echo > $TRACE_DIR/trace

# function_graph 설정
echo function_graph > $TRACE_DIR/current_tracer

# OverlayFS 관련 함수 필터
cat << 'EOF' > $TRACE_DIR/set_graph_function
ovl_copy_up
ovl_copy_up_start
ovl_copy_up_data
ovl_copy_up_inode
EOF

# 추적 시작
echo 1 > $TRACE_DIR/tracing_on
echo "추적 시작. 컨테이너에서 파일을 수정하세요..."

# 이벤트 대기
sleep 10

# 추적 중단
echo 0 > $TRACE_DIR/tracing_on

# 결과 저장
cat $TRACE_DIR/trace > /tmp/overlayfs-trace.txt
echo "결과 저장: /tmp/overlayfs-trace.txt"
echo "이벤트 수: $(grep -c "ovl_copy_up()" /tmp/overlayfs-trace.txt)"

# 초기화
echo nop > $TRACE_DIR/current_tracer
```

### 이벤트 추적 (tracepoint)

ftrace의 tracepoint는 커널 개발자가 미리 정의해 둔 추적 지점이다. kprobe보다 안정적이고 구조화된 데이터를 제공한다:

```bash
# 사용 가능한 tracepoint 목록
ls /sys/kernel/tracing/events/

# 주요 서브시스템
ls /sys/kernel/tracing/events/
# block/ ext4/ kmem/ net/ oom/ sched/ syscalls/ vmscan/ ...

# net 서브시스템 이벤트
ls /sys/kernel/tracing/events/net/
# net_dev_queue  net_dev_xmit  napi_gro_receive_entry  ...

# 특정 이벤트 활성화
echo 1 > /sys/kernel/tracing/events/net/net_dev_xmit/enable

# 이벤트 형식 확인
cat /sys/kernel/tracing/events/net/net_dev_xmit/format
```

**cgroup OOM 이벤트 추적 (Kubernetes Pod OOM 분석):**

```bash
# OOM 관련 이벤트 활성화
echo 1 > /sys/kernel/tracing/events/oom/mark_victim/enable
echo 1 > /sys/kernel/tracing/events/vmscan/mm_oom_victim/enable

# 추적 시작
echo 1 > /sys/kernel/tracing/tracing_on

# OOM 발생 후
cat /sys/kernel/tracing/trace | grep -A5 "oom\|killed"
```

**스케줄러 레이턴시 추적:**

```bash
# 태스크 웨이크업 레이턴시 tracer
echo wakeup > /sys/kernel/tracing/current_tracer
echo 1 > /sys/kernel/tracing/tracing_on
sleep 5
echo 0 > /sys/kernel/tracing/tracing_on

# 최대 레이턴시 확인
cat /sys/kernel/tracing/tracing_max_latency
# 1234 (마이크로초)
```

### ftrace 결과 분석 도구

**trace-cmd: ftrace 프론트엔드**

```bash
# trace-cmd 설치
sudo apt-get install trace-cmd

# 간편한 레코딩
sudo trace-cmd record \
  -p function_graph \
  -g ovl_copy_up \
  -e net:net_dev_xmit \
  sleep 10

# 보고서 생성
trace-cmd report | head -100

# KernelShark GUI로 분석
sudo apt-get install kernelshark
kernelshark trace.dat
```

**perf-trace: syscall 수준 추적**

```bash
# 모든 시스템콜 추적 (특정 프로세스)
sudo perf trace -p $(pgrep containerd) \
  --no-syscalls \
  -e 'net:*' \
  sleep 5
```

---

## C.6 커널 소스 읽기 팁

### 함수 찾기

```bash
# 특정 함수 정의 찾기
grep -rn "^int ovl_copy_up\|^static int ovl_copy_up" fs/overlayfs/
# 또는 ctags로
vim -t ovl_copy_up

# 함수 호출자 찾기 (call graph)
grep -rn "ovl_copy_up(" fs/overlayfs/ --include="*.c"
```

### 매크로와 인라인 함수 이해

커널 코드는 성능을 위해 매크로와 인라인 함수를 많이 사용한다:

```bash
# container_of 매크로 정의 찾기
grep -rn "define container_of" include/linux/
# include/linux/kernel.h:
# #define container_of(ptr, type, member) ...

# list_entry 찾기
grep -rn "#define list_entry" include/linux/list.h
```

### 커널 자료구조 탐색

```c
// task_struct: 프로세스/스레드 정보
// include/linux/sched.h
struct task_struct {
    volatile long       state;
    struct nsproxy      *nsproxy;    // namespace 참조
    struct css_set      *cgroups;    // cgroup 참조
    struct mm_struct    *mm;         // 메모리 맵
    pid_t               pid;
    char                comm[TASK_COMM_LEN]; // 프로세스 이름
    // ...
};

// nsproxy: namespace 모음
// include/linux/nsproxy.h
struct nsproxy {
    atomic_t        count;
    struct uts_namespace    *uts_ns;
    struct ipc_namespace    *ipc_ns;
    struct mnt_namespace    *mnt_ns;
    struct pid_namespace    *pid_ns_for_children;
    struct net              *net_ns;
    struct cgroup_namespace *cgroup_ns;
};
```

이 구조체들이 서로 어떻게 연결되는지 이해하는 것이 커널-Kubernetes 연결의 핵심이다.

---

이 부록이 제공하는 도구와 방법을 통해 Kubernetes가 의존하는 Linux 커널 기능을 소스 코드 수준에서 직접 확인하고 추적할 수 있다. 커널 소스 탐색은 처음에는 낯설지만, 구조가 일관되므로 한번 패턴을 익히면 어떤 서브시스템이든 탐색할 수 있게 된다.
