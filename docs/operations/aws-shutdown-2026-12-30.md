# pokeca AWS 운영 종료 기록

2026년 12월 30일(KST), artpokeca.com 운영을 종료했다. GitHub의 소스와 로컬 개발 환경은 사용할 수 있다. AWS 운영 DB, 스냅샷, 업로드 파일은 별도 백업 없이 삭제했다. 종료 후 리소스 목록을 재검토한 결과 pokeca에 신규 정기 요금을 발생시키는 AWS 리소스는 확인되지 않았다. 이 판단은 리소스 상태를 기준으로 하며 종료 후 신규 사용료는 청구 집계가 갱신된 뒤 확인할 수 있다.

## 청구 내역

| 청구 기간 | AWS 콘솔에서 확인한 금액 | 주요 항목 |
| --- | ---: | --- |
| 2026년 11월 | **66,766원** 청구 | RDS $20.76, 도메인 최초 등록 $16.00, EC2 $3.75, VPC $3.16 |
| 2026년 12월 | **$31.82** 예상액 | RDS $20.04, EC2 $4.12, 공인 IPv4 $3.50, Route 53 호스팅 영역 $0.50 등 |

금액은 해당 AWS 계정의 월별 청구서에 표시된 값이다. 주요 항목은 세전이며 표에 생략된 서비스와 세금도 총액에 반영된다. 12월 예상액은 종료 전 사용분이 포함된 누적액이며 12월 30일 밤에 다시 확인했다. 계정을 공유하는 다른 프로젝트의 리소스와 비용은 종료 범위에서 제외했다. [AWS 청구서](https://us-east-1.console.aws.amazon.com/billing/home#/bills) · [AWS 청구 집계 안내](https://docs.aws.amazon.com/cost-management/latest/userguide/differences-billing-data-cost-explorer-data.html)

12월 RDS $20.04는 PostgreSQL 인스턴스 698시간에 대한 **$17.45**와 할당 스토리지 **$2.59**였다. NAT용 EC2 $4.12도 실행료 $3.76과 EBS $0.36으로 나뉘었다. 트래픽이 적어도 DB와 NAT가 켜져 있으면 시간당 요금이 쌓인다. 도메인 등록비는 연 단위이며 DNS 호스팅 영역 요금과 별개였다.

RDS는 `db.t4g.micro`, 단일 AZ, PostgreSQL 16, gp2 **20 GiB**였다. 20 GiB는 선택한 RDS PostgreSQL SSD 구성의 최소 할당량이다. CloudWatch의 마지막 유효 측정값은 12월 30일 07:25 KST에 여유 공간 18,238,590,976바이트였으며, 할당량에서 이를 빼면 약 **3.0 GiB(3.2 GB)**를 사용했다. 이 값에는 DB 디스크의 내부 파일도 포함되며 압축 백업 크기는 측정하지 않았다. 원본 도안과 이미지는 S3에 따로 보관했다. [RDS 최소 저장 용량](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBInstance.html) · [RDS CloudWatch 지표](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html)

초기 비용 추정은 프리티어 적용을 전제로 했다. 실제 청구서에서는 위 실행료와 저장료가 발생했다. RDS를 일시 중지하면 실행료만 멈추고 저장료는 계속 붙으며, 7일이 지나면 자동으로 다시 시작된다. 이번에는 중지 후 인스턴스와 백업까지 삭제했다. [AWS RDS 프리티어](https://aws.amazon.com/rds/pricing/) · [RDS 일시 중지](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_StopInstance.html)

## 종료 전 런타임

| 계층 | 운영 당시 구성 |
| --- | --- |
| 공개 진입점 | Route 53의 artpokeca.com → CloudFront. TLS 인증서는 미국 동부 버지니아 북부 ACM에 발급했다. |
| 애플리케이션 | 도쿄의 HTTP API Gateway → OpenNext로 패키징한 Next.js 16 앱·이미지 Lambda(Node.js 22). 헬스체크와 DB 마이그레이션 Lambda는 Node.js 20이었다. |
| 데이터·인증 | 사설 VPC의 RDS PostgreSQL 16에 Drizzle로 연결했다. Auth.js가 로그인과 세션을 처리했다. NAT용 EC2가 사설 런타임의 외부 연결을 제공했다. |
| 파일 | CloudFront가 OAC를 통해 S3 정적 에셋에 접근했다. 사용자 업로드와 동의 증빙은 각각 별도 S3 버킷에 저장했다. Terraform 상태 버킷은 서울에 있었다. |
| 배포 | GitHub Actions가 OIDC로 운영 AWS 역할을 사용해 DB 마이그레이션, 앱 배포, 운영 점검을 실행했다. |

구성 근거는 [Terraform](../../infra/), [운영 배포 워크플로](../../.github/workflows/deploy-production.yml), [이전 기록](../superpowers/2026-11-02-aws-phase2-journey.md)을 참고한다.

## 종료 결과와 검증

| 영역 | 처리 및 확인 결과 |
| --- | --- |
| 데이터베이스 | RDS 인스턴스와 수동 스냅샷을 삭제했다. 인스턴스 목록과 보존된 자동 백업 목록에 pokeca 항목이 없는 것을 확인했다. 새 최종 스냅샷은 생성하지 않았다. |
| 스토리지 | 정적 에셋, 업로드, 동의 증빙, Terraform 상태 버킷 4개를 객체 버전까지 비운 뒤 삭제했다. 계정의 S3 목록에서 pokeca 버킷이 빠진 것을 확인했다. |
| 실행 환경 | Lambda 함수 4개와 로그 그룹 5개, API Gateway API 2개, NAT EC2 및 EBS 루트 디스크, ECR 저장소를 삭제했다. 공인 IPv4를 반환했고 도쿄의 NAT 게이트웨이 및 VPC 엔드포인트 목록도 확인했다. |
| 네트워크·권한 | AWS가 Lambda의 사설 네트워크 인터페이스 2개를 해제한 뒤 전용 VPC와 하위 네트워크, 남은 Lambda 실행 역할을 삭제했다. 운영 배포 IAM 역할과 RDS 서브넷 그룹도 삭제했다. |
| 배포·도메인 | CloudFront 배포·함수·OAC, ACM 인증서와 Route 53 호스팅 영역을 삭제했다. DNS 조회에서 서비스 주소가 반환되지 않았고 GitHub의 운영 배포 워크플로는 수동 비활성화 상태였다. |
| 예약 삭제 | `pokeca/db` 비밀값은 7일 후 삭제하도록 예약했다. AWS는 예약 삭제 상태부터 비밀값 요금을 청구하지 않는다. |
| 도메인 등록 | 이미 등록한 도메인의 자동 갱신을 껐다. 등록은 2027년 11월 7일 만료까지 유지된다. |

[AWS Secrets Manager 삭제 안내](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_delete-secret.html) · [도메인 자동 갱신 안내](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-enable-disable-auto-renewal.html)

## 다시 작업할 때

- **로컬에서 개발할 때**는 [README](../../README.md)의 PostgreSQL 개발 환경과 저장소의 [마이그레이션·기준 SQL](../../infra/db/), [카드 데이터](../../data/README.md)를 사용한다. 운영 회원 정보, 업로드, 동의 증빙은 이 파일들로 복원할 수 없다.
- **공개 운영을 재개할 때**는 배포 전 비용과 유지 조건을 정한다. 무료 제공 조건은 실제 계정에 적용되는지 확인하고, DB 상시 실행, 공인 IP, 스토리지, DNS 및 도메인 등록을 따로 계산한다. 운영 인프라, Terraform 상태, 배포 역할을 새로 준비하고 워크플로 변수는 새 리소스 값으로 갱신한다.
- **청구에서 다시 확인할 때**는 집계가 갱신된 뒤 AWS Billing에서 종료일 이후의 서비스·리전별 사용량을 확인한다. 종료 전 사용분은 현재 청구 기간에 남고 계정의 다른 프로젝트 비용은 계속 표시될 수 있다.
