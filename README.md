# SentriX Collection

[SentriX 전체 소개](https://github.com/seNNTRIX) · [시스템 아키텍처](https://github.com/seNNTRIX/.github/blob/main/docs/architecture.md) · [검증 결과](https://github.com/seNNTRIX/.github/blob/main/docs/validation.md)

Kubernetes MSA 환경에서 정상·장애 관측 데이터를 수집하고 실제 장애를 주입하는 저장소입니다. 수집 환경, 사용자 부하, 실행 manifest와 품질 검사 결과를 함께 남겨 모델 학습과 운영 검증에 사용합니다.

Online Boutique는 시험용 애플리케이션입니다. 이 저장소의 목적은 쇼핑몰 개발이 아니라 **관측·장애 주입·영향 확인을 반복 가능한 조건으로 묶는 것**입니다.

## 수집 구조

```mermaid
flowchart LR
  Load[k6 사용자 부하] --> App[Kubernetes MSA]
  Chaos[Chaos Mesh] -->|장애 주입| App
  App --> O[OpenTelemetry]
  O --> Backends[Prometheus / Loki / Tempo]
  App --> Metrics[클러스터·컨테이너 지표]
  Metrics --> Backends
  Backends --> Export[구간별 export]
  Export --> Gate[품질 검사]
  Gate --> Runs[manifest·관측 데이터·결과]
  Runs --> ML[특징 계산 및 모델 평가]
```

## 데이터와 검증 범위

- `linux-v1`: 정상 대조 69회, 장애 69회, 총 138회 수집.
- 장애 조건: CPU 포화, Pod 중단, 특정 호출 경로의 지연·패킷 손실, 트래픽 급증.
- 개입 성공과 실제 영향, 관측 품질을 따로 확인합니다. 수집한 실행 수가 곧 유효 평가 건수는 아닙니다.
- 전시 실험실은 실제 장애 주입을 사용합니다. 저장된 실험 재분석 도구와 분리되어 있습니다.

원본 run은 용량과 환경 정보 때문에 전부 Git에 포함하지 않습니다. 공개 평가 결과와 전시 운영 결과는 [검증 문서](https://github.com/seNNTRIX/.github/blob/main/docs/validation.md)에서 구분해 확인합니다.

## Linux 환경 준비

Ubuntu·k3s 기반 실행은 [`linux/README.md`](linux/README.md)가 기준입니다. 저장소 루트에서 사전 점검부터 실행합니다.

```sh
bash linux/00-preflight.sh
```

사전 점검 후 k3s·CLI·Python 환경 설치, 스택 배포, 계측 확인, 장애 capability 검사, 부하 capacity 측정, 조건 고정, 일정 생성 순서로 진행합니다. 설치와 장애 주입은 클러스터를 변경합니다. 분리된 시험 환경에서 실행합니다. 버전은 `linux/config/versions.env`, 실제 설치 기록은 검증 산출물을 확인합니다.

Docker Desktop의 이전 실행 경로는 Linux 수집 환경과 자원·네트워크 조건이 다릅니다. 운영 검증 결과를 그대로 재현한다고 간주하지 않습니다.

## 폴더 안내

| 경로 | 내용 |
|---|---|
| [`deploy/`](deploy) | 애플리케이션과 관측 스택 배포 설정 |
| [`linux/`](linux) | Linux 설치·검증·실험 실행 |
| [`workload/`](workload) | k6 사용자 부하와 프로필 |
| [`recorder/`](recorder) | 요청별 결과 기록 |
| [`identity/`](identity) | 서비스 식별 규칙 |
| [`smoke/`](smoke) | 수집 품질 검사 |
| [`scripts/`](scripts) | 실행 orchestration과 manifest 생성 |
| [`handoff/linux-v1/`](handoff/linux-v1) | 수집 데이터 인계 안내 |
| [`exhibition/`](exhibition) | 실제 주입 실험실·공개 조회 프록시·운영 검증 기록 |

## 장애 실험실

실험 전 정상 관측 상태를 확인하고, 적용·탐지·해제·복구를 별도 단계로 표시합니다. 실험 대상 정보는 결과 검증에 사용하며 모델에 정답으로 주입하지 않습니다. CPU·Pod와 호출 경로 장애의 선택 대상은 계측 가능한 서비스와 실제 호출 관계로 제한합니다.

```sh
python3 -m unittest discover -s exhibition
```

실행 조건과 과거 실패·재시험 기록은 [`exhibition/README.md`](exhibition/README.md)에 있습니다. 이 문서의 로컬 포트와 임시 공개 URL은 당시 운영 기록이며 현재 실행 중인 서버 주소를 보장하지 않습니다. 전시 서버는 종료했습니다.

## 연구와의 연결

수집 데이터 정규화·모델 평가 규칙은 [`sentrix-ml`](https://github.com/seNNTRIX/sentrix-ml), 온라인 특징 계산은 [`sentrix-features`](https://github.com/seNNTRIX/sentrix-features)가 담당합니다. 수집 경계·라벨·정상 대조가 달라지면 모델 성능도 달라질 수 있으므로 실행 manifest와 품질 결과를 함께 보관합니다.
