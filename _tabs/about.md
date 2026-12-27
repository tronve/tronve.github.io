---
icon: fas fa-info-circle
order: 4
description: 만든 기능도, 정상이라는 표시도 직접 돌려 확인하는 백엔드·DevOps 개발자 권민찬입니다.
---

만든 기능도, "정상"이라는 표시도 가설로 보고 실제로 동작하는지 끝까지 확인하는 개발자 권민찬입니다.
{: .tv-page-lead }

중앙대학교 소프트웨어학부에서 공부하고 있습니다. Spring으로 워크플로 엔진의 실행 부분을 만들었고, 그 엔진이 돌아가는 서버를 일부러 지우고 버전을 되돌려 가며 복구를 연습했습니다. 화이트햇 스쿨에서는 8명이 만든 EKS 공급망 보안 프로젝트의 PM을 맡아 공격 시나리오를 직접 실행했습니다.

서비스를 만들고 운영할수록 "이 구조는 정말 안전한가"라는 질문이 커져, 백엔드와 인프라, 클라우드 보안을 함께 공부하고 있습니다. 지금은 HSPACE 나이츠 프론티어 3기에서 운영체제와 네트워크 같은 기초를 다시 다지고 있습니다.

## 일하는 방식

### 테스트가 통과해도 끝까지 돌려 봅니다

단위 테스트를 모두 통과한 엔진을 시연 연습에서 돌리다가, [주문은 실패했는데 재고만 빠지는 문제](/posts/drimflow-rollback/)를 찾았습니다. 트랜잭션을 다시 설계하고 실제로 커밋하는 통합 테스트로 고정했습니다.

### 정상이라는 표시를 그대로 믿지 않습니다

[`Ready`로 표시된 보안 정책이 서명 없는 이미지를 통과시키고 있었습니다.](/posts/kyverno-ready-but-not-enforcing/) 원인을 찾은 뒤에는 정책이 실제로 막는지 시험하는 점검 스크립트를 만들었고, 이틀 동안 이상 두 건을 더 찾았습니다.

서버를 점검할 때도 같았습니다. [백업 타이머는 켜져 있었지만 백업은 세 번 모두 거부되고 있었습니다.](/posts/security-audit-isms-p/)

### 틀린 가설도 남깁니다

[재고가 1개 어긋난 원인](/posts/inventory-off-by-one/)을 찾을 때 첫 가설은 틀렸습니다. 그럴듯한 설명을 바로 고치지 않고 따로 떼어 시험한 덕분에 진짜 원인을 찾았습니다. 결과를 적을 때는 한계와 실패한 시도도 함께 적습니다.

### 생각이 다르면 질문부터 꺼냅니다

팀에서 요구사항 해석이 갈렸을 때 주장 대신 "기능의 형태를 어떻게 알아내는가"를 물었습니다. 서로 다르게 이해한 부분이 드러났고, 두 해석을 합쳐 방향을 정했습니다.

## 기술

굵은 글씨는 주로 쓰는 기술, 아래 줄은 프로젝트에서 써 본 기술입니다.

<dl class="tv-timeline" markdown="0">
  <dt>백엔드</dt>
  <dd><strong>Java 17·21, Spring Boot, JPA, JDBC</strong>Python, Django, FastAPI, Kotlin, Firebase</dd>
  <dt>데이터베이스</dt>
  <dd><strong>PostgreSQL, MySQL, Flyway, Testcontainers</strong>pgvector, Firestore</dd>
  <dt>인프라</dt>
  <dd><strong>AWS(EC2, RDS, S3, EKS, ECR, IAM), Docker, Nginx, GitHub Actions, Linux, Ansible</strong>Terraform, k3s, Helm, ArgoCD, Prometheus, Grafana, systemd</dd>
  <dt>보안</dt>
  <dd><strong>Kyverno, Cosign, Falco, Trivy, Gitleaks</strong>seccomp, BPF, C</dd>
</dl>

## AI를 쓰는 방식

백엔드에서는 설계 검토와 테스트 작성에, 인프라에서는 구성 코드의 초안을 잡는 데 Claude를 씁니다. 세 가지는 지킵니다.

1. 엔진 설계와 서버에서 하는 훈련, 측정은 직접 합니다.
2. AI가 만든 결과도 가설로 보고 설계와 맞춰 봅니다.
3. 제 말로 설명할 수 없는 결과는 코드에 넣지 않습니다.

## 활동

<dl class="tv-timeline" markdown="0">
  <dt>2026.11 - 2027.05</dt>
  <dd><strong>HSPACE 나이츠 프론티어 3기</strong>운영체제, 네트워크 등 보안 기초</dd>
  <dt>2026.09 - 2026.12</dt>
  <dd><strong>드림시스 산학협력 캡스톤</strong><a href="{{ '/posts/drimflow-execution-engine/' | relative_url }}">DrimFlow</a> 실행 엔진, <a href="{{ '/posts/postgres-dr-lab/' | relative_url }}">재해 복구 훈련</a>, <a href="{{ '/posts/kubernetes-rollback-drain/' | relative_url }}">Kubernetes 배포</a>, <a href="{{ '/posts/security-audit-isms-p/' | relative_url }}">보안 점검</a></dd>
  <dt>2026.06 - 2026.12</dt>
  <dd><strong>화이트햇 스쿨 4기</strong><a href="{{ '/posts/whitehat-4th-project-retro/' | relative_url }}">EKS 공급망 보안</a> 팀 프로젝트 PM</dd>
  <dt>2026.03 - 2026.12</dt>
  <dd><strong>멋쟁이사자처럼 14기</strong>백엔드 파트, 해커톤 <a href="{{ '/posts/ondam-backend-retro/' | relative_url }}">온담</a>과 <a href="{{ '/posts/sajarok-ai-evidence/' | relative_url }}">사자록</a></dd>
  <dt>2022.03 - 2028.02</dt>
  <dd><strong>중앙대학교 소프트웨어학부</strong>2028년 2월 졸업 예정</dd>
</dl>

## 수상과 자격증

<dl class="tv-timeline" markdown="0">
  <dt>2026.10</dt>
  <dd><strong>IoT 가전분야 캡스톤디자인 경진대회 아이디어상</strong>EV 배터리 셀 단위 조기경보</dd>
  <dt>2026.09</dt>
  <dd><strong>중앙대학교 경영경제대학 창업 공모전 우수상</strong>발표·면접 AI 코칭 서비스 PITA</dd>
  <dt>2026.01</dt>
  <dd><strong>리눅스마스터 2급</strong></dd>
  <dt>2025.12</dt>
  <dd><strong>SQLD, 네트워크관리사 2급</strong></dd>
</dl>

## 블로그와 연락

글은 백엔드, 인프라, 보안으로 나누어 적습니다. 결과뿐 아니라 어디서 막혔고 어떤 질문으로 풀었는지를 함께 남기려고 합니다.

GitHub: [github.com/tronve](https://github.com/tronve)
