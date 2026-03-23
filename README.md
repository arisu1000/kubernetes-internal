# Kubernetes 내부 동작 완전 분석

> K8s 소스 코드와 Linux 커널로 이해하는 Kubernetes Internals

## 개요

이 책은 Kubernetes 1.35 (Timbernetes) 기준으로 내부 동작을 소스 코드 수준에서 분석합니다.
단순한 사용법이 아닌, Kubernetes 소스 코드 → Linux 커널 소스 코드까지 연계해서 분석하는
깊이 있는 레퍼런스 북입니다.

## 대상 독자

- Kubernetes를 운영하거나 기여하고자 하는 시니어 개발자/엔지니어
- Linux 커널 지식을 갖춘 SRE/플랫폼 엔지니어
- Kubernetes 내부 동작의 원리를 깊이 이해하고 싶은 분

## 기준 버전

- **Kubernetes**: 1.35 (Timbernetes)
- **Linux Kernel**: 6.x
- **Go**: 1.25.x

## 디렉토리 구조

```
kubernetes-internal/
├── README.md               # 이 파일
├── OUTLINE.md              # 전체 목차 및 진행 상태
├── diagrams/               # 다이어그램 소스 파일 (Mermaid, draw.io)
├── manuscript/             # 원고 본문 (Markdown)
│   ├── part01-foundations/
│   ├── part02-control-plane/
│   ├── part03-data-plane/
│   ├── part04-networking/
│   ├── part05-storage/
│   ├── part06-security/
│   └── part07-advanced/
├── code-examples/          # 예제 코드 및 K8s 소스 참조
└── references/             # 참고문헌, 소스 경로 목록
```

## 집필 규칙

### 챕터 구성 형식

각 챕터는 다음 구조를 따릅니다:

1. **개요** - 챕터 내용 요약 및 K8s ↔ Linux 연결점
2. **본문 섹션들** - 각 소주제별:
   - K8s 소스 분석 (소스 경로 + 핵심 코드)
   - Linux 커널 연계 (커널 소스 경로 + syscall/기능 설명)
   - 다이어그램 (Mermaid 인라인)
3. **요약**

### 소스 코드 참조 방식

```markdown
<!-- K8s 소스 참조 -->
`kubernetes/kubernetes@v1.35` - `pkg/kubelet/kubelet.go:L123`

<!-- Linux 커널 소스 참조 -->
`torvalds/linux` - `kernel/cgroup/cgroup.c:L456`
```

### 다이어그램 도구

- **Mermaid**: 시퀀스 다이어그램, 상태 전환도, 플로우차트 (원고 내 인라인)
- **draw.io**: 복잡한 아키텍처 개요도 (`diagrams/` 디렉토리)

## 진행 상태

`OUTLINE.md` 참조
