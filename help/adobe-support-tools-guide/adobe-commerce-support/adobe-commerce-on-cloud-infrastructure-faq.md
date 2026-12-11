---
title: 클라우드 인프라의 Adobe Commerce FAQ
description: 서비스 업그레이드, 유지 관리, 백업, 확장, 지원 등 클라우드 인프라의 Adobe Commerce에 대해 일반적인 질문에 대한 답변을 찾아보십시오.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## 클라우드 인프라의 Adobe Commerce FAQ

클라우드 인프라에서 Adobe Commerce을 위한 서비스 업그레이드, 유지 관리, 용량 및 연결에 대한 일반적인 질문에 대한 답변을 찾아보십시오. 요구 사항 및 잠재적인 다운타임은 프로젝트, 환경 및 요청된 변경 사항에 따라 다릅니다. 변경하기 전에 Adobe Commerce 지원에서 필요한 유지 관리 창과 다음 단계를 확인하십시오.

### &#x200B;1. 변경 요청 및 예약

#### 서비스 설치 또는 업그레이드를 요청하려면 어떻게 해야 합니까?

Pro Staging 및 Production의 경우, 다음과 함께 Adobe Commerce 지원 티켓을 제출하십시오.

- 프로젝트 및 환경.
- 변경할 서비스(예: MariaDB, Redis/Valkey, OpenSearch 또는 RabbitMQ) 및 요청한 버전.
- 업데이트된 프로젝트 구성 파일입니다.
- 프로덕션의 경우 UTC로 기본 설정 유지 관리 창.

Adobe은 인프라 측 변경 사항을 처리합니다. 팀이 필요에 따라 `.magento/services.yaml` 및 `.magento.app.yaml`을(를) 업데이트한 다음 프로젝트 구성을 배포하여 변경 내용이 적용되도록 해야 합니다.

[서비스 구성](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/configure/service/services-yaml)을 참조하세요.

#### Pro Staging 서비스 변경을 미리 예약할 수 있습니까?

아니요. Pro Staging 변경 사항은 프로덕션처럼 미리 예약되지 않고 요청 시 처리됩니다.

#### Pro Production 서비스 업그레이드에 얼마나 많은 알림이 필요합니까?

Adobe 인프라에 최소 48시간 영업시간 통지를 합니다.

- 기본 유지 관리 기간을 UTC로 요청합니다.
- 변경 일정을 고려하기 전에 Adobe 지원부의 최종 확인을 기다리십시오.
- Adobe은 변경하는 동안 유지 관리 모드를 권장합니다.

[서비스 업데이트 모범 사례](https://experienceleague.adobe.com/ko/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services)를 참조하세요.

### &#x200B;2. 서비스 업그레이드 및 애플리케이션 책임

#### Adobe은 무엇을 업그레이드하고 내 팀은 무엇을 업그레이드합니까?

Adobe은 Pro Staging 및 프로덕션에서 MariaDB, Valkey/Redis, OpenSearch 및 RabbitMQ와 같은 인프라 서비스를 업그레이드합니다. 서비스 버전을 업그레이드하려면 `.magento/services.yaml`을(를) 대상 버전으로 업데이트하십시오. Pro Staging 및 Production에서 이 파일만 변경해도 서비스 버전 변경은 적용되지 않습니다. [.magento/services.yaml 예제](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml)를 참조하십시오. 팀은 `.magento.app.yaml`을(를) 통해 PHP 버전을 관리하고 `composer.json` 및 `composer.lock`을(를) 통해 종속성 업데이트를 포함하여 작성기 종속성을 관리합니다. 또한 팀은 Commerce 애플리케이션 및 확장을 업그레이드하고 필요한 애플리케이션 및 프로젝트 구성 변경 사항을 배포해야 합니다.

프로덕션에서 서비스를 업그레이드하기 전에 Pro Staging과 같은 비프로덕션 환경에서 업그레이드를 테스트하십시오.

#### 여러 서비스를 한 번에 업그레이드할 수 있습니까?

예. MariaDB, Redis/Valkey, OpenSearch 및 RabbitMQ와 같은 여러 서비스를 하나의 프로덕션 유지 관리 창에서 업그레이드할 수 있습니다.

- 순서는 버전 호환성에 따라 다릅니다.
- 일부 데이터베이스를 업그레이드하려면 먼저 운영 체제를 업그레이드해야 합니다.
- Pro Staging에서 결합된 변경 사항을 테스트한 다음 Adobe 지원을 통해 프로덕션 계획 및 유지 관리 창을 확인합니다.

[Commerce 버전 업그레이드](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)를 참조하십시오.

#### Pro Integration에서 직접 서비스를 업그레이드할 수 있습니까?

예. Pro Integration의 서비스 업그레이드는 셀프 서비스입니다.

1. `.magento/services.yaml`에서 서비스 버전을 업데이트합니다.
1. `.magento.app.yaml`에 필요한 변경 작업을 수행합니다.
1. 해당 통합 환경에 변경 사항을 커밋하고 배포합니다.

사용 중인 Adobe Commerce 버전과 호환되는 서비스 버전을 사용하십시오.

#### RabbitMQ 업그레이드가 큐에 있는 메시지를 유지합니까?

아니요. 보류 중인 메시지는 RabbitMQ 업그레이드에서도 유지되지 않으며 큐 자체를 다시 만들어야 할 수도 있습니다. 업그레이드 전에 소비자가 처리를 완료하여 대기열이 비어 있도록 한 다음 유지 관리 모드를 활성화하고 cron 을 중지하여 새 메시지가 추가되지 않도록 하십시오. 업그레이드 후 환경을 다시 배포하여 큐를 다시 만든 다음 소비자가 메시지를 다시 실행하고 있는지 확인합니다.

#### OpenSearch 업그레이드가 검색 데이터를 유지합니까?

제품 및 카탈로그 데이터는 OpenSearch가 아닌 Commerce 데이터베이스에 저장되므로 안전합니다. 그러나 검색 인덱스는 안정적으로 이월되지 않으므로 업그레이드 후 전체 다시 인덱스로 다시 빌드해야 합니다. 색인 재지정이 완료될 때까지 검색 및 범주 결과에서 제품이 누락될 수 있으므로 사용량이 적은 시간 동안 업그레이드 및 색인 재지정을 예약하십시오. 리인덱싱 시간은 카탈로그 크기에 따라 다릅니다. 작은 카탈로그의 경우 분 단위부터 큰 카탈로그의 경우 몇 시간까지가 좋습니다.

[OpenSearch 서비스 설정](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/configure/service/opensearch)을 참조하십시오.

#### Redis에서 Valkey로 이동할 때 세션과 캐시가 유지됩니까?

아니요. 스위치를 새 캐시를 만드는 것으로 취급합니다. 기존 캐시 및 세션 데이터는 유지되지 않으며 마이그레이션 후 사용자가 로그아웃됩니다. 트래픽이 적은 창에 대한 변경 계획을 수립합니다.

[Valkey 서비스 설정](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/configure/service/valkey)을(를) 참조하십시오.

### &#x200B;3. 다운타임 및 업그레이드 준비

#### 다운타임이 전혀 없으십니까?

아니요. Adobe은 서비스 업그레이드를 위한 무중단 다운타임을 보장하지 않습니다. 변경, 배포, 필요한 리인덱싱 및 유효성 검사에 필요한 시간을 허용하는 유지 관리 기간을 계획합니다.

#### 프로덕션 업그레이드 중에 사용할 수 있는 사람은 누구입니까?

팀 또는 구현 파트너의 엔지니어는 온라인 상태로 유지되어야 하며 예약된 프로덕션 업그레이드 창 전체에서 사용할 수 있어야 Adobe 지원과 조정하고, 필요에 따라 유지 관리 모드 및 배포를 활성화하고, 중요한 애플리케이션 및 비즈니스 워크플로우를 확인할 수 있습니다. 트래픽이 적은 기간 동안 예약하거나 유지 관리 모드를 활성화해도 이 요구 사항이 충족되지 않습니다.

[업그레이드 중 고객 가용성](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades)을 확인하세요.

#### 상점 및 관리자를 계속 사용할 수 있습니까?

계획된 서비스 변경의 경우 Adobe 지원에 따라 작업이 시작되기 전에 유지 관리 모드를 활성화합니다. 유지 관리 모드가 활성화된 동안에는 고객이 상점 앞에 액세스할 수 없습니다. 관리자 액세스는 서비스 다시 시작 또는 배포의 영향을 받을 수도 있습니다. Adobe 지원을 통해 예상되는 영향을 확인합니다. 변경 후 유지 관리 모드를 비활성화하기 전에 상점, 관리자 및 중요 워크플로우의 유효성을 검사하십시오.

#### 서비스 업그레이드는 얼마나 걸립니까?

보장된 업그레이드 기간은 없습니다. 다음 예상 값은 계획에 도움이 될 수 있습니다.

- **데이터베이스 백업:** 데이터베이스 크기에 따라 약 30분에서 1.5시간.
- **MariaDB와 같은 프로덕션 서비스 업그레이드:** 유지 관리 모드에서 약 1~1.5시간.
- **MariaDB, Redis/Valkey, OpenSearch 및 RabbitMQ와 관련된 결합된 서비스 변경:**&#x200B;은(는) 하나의 유지 관리 창에서 몇 시간이 걸릴 수 있습니다. 팀은 모든 PHP 버전 변경, 작성기 종속성 업데이트, Commerce 애플리케이션 및 확장 업그레이드, 필요한 프로젝트 구성 변경 등을 관리하며 서비스 변경과 함께 배포를 조정합니다.
- **필요한 경우 운영 체제 업그레이드:** 노드당 약 1시간. 유지 관리 모드를 2~3시간 일찍 시작해야 할 수 있습니다.

이는 예상치이며 보증이 아닙니다. 스테이징 업그레이드의 타이밍을 사용하여 프로덕션을 계획하는 데 도움이 됩니다. 프로덕션 서비스를 업그레이드하려면 미리 알림을 받아야 합니다. 위의 [일정 요구 사항](#how-much-notice-is-needed-for-a-pro-production-service-upgrade)을 참조하세요.

#### 서비스를 업그레이드한 후 어떻게 해야 합니까?

`.magento/services.yaml`이(가) 업그레이드된 서비스 버전을 반영하고 `.magento.app.yaml`에 필요한 관계 또는 응용 프로그램 구성 변경 내용이 포함되어 있는지 확인하십시오. 업그레이드 요청에 대해 이러한 파일을 이미 업데이트한 경우 완료된 변경 사항과 일치하는지 확인하십시오.

Commerce 애플리케이션 버전이 변경되지 않았더라도 Adobe이 서비스 변경을 완료한 후 환경을 배포합니다. OpenSearch의 경우 전체 색인 재지정을 계획합니다. RabbitMQ의 경우 재배포하여 메시지 대기열을 다시 초기화합니다. 그런 다음 팀으로 하여금 상점, 관리자 및 주요 애플리케이션 워크플로우를 테스트한 후 업그레이드를 완료하도록 하십시오.

[Commerce 버전 업그레이드](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)를 참조하십시오.

### &#x200B;4. 운영 체제 유지 관리

이 섹션에서는 표준 클라우드 인프라 운영 체제 유지 관리 프로세스에 대해 설명합니다. AMS 고객은 2026년 5월부터 실제로 다른 프로세스를 따릅니다. 일부 Ultimate 프로젝트는 예외적으로 AMS 프로세스를 따를 수 있습니다. 이는 프로젝트별로 다르므로 가정해서는 안 됩니다. Adobe Commerce 지원을 통해 프로젝트에 적용 가능한 프로세스, 일정 및 알림 타임라인을 확인합니다.

#### 운영 체제 업그레이드는 어떻게 처리됩니까?

표준 프로세스에 따라 Adobe은 일상적인 운영 체제, OS 종속 패키지, 부수적 서비스 및 보안 업데이트를 수행합니다. 시기 및 사전 알림은 해당 프로세스 및 환경에 따라 다릅니다. Adobe 지원에서는 프로젝트의 유지 관리 기간을 확인합니다.

- 스테이징 및 프로덕션 업그레이드는 별도로 예약됩니다.
- 업그레이드 기간은 적용 가능한 프로세스, 프로젝트 구성 및 클러스터 크기에 따라 다릅니다. Adobe 지원에서는 프로젝트에 대한 예상 값을 확인합니다.
- 총 기간은 클러스터의 크기에 따라 다릅니다.

#### 운영 체제 업그레이드에 대한 알림이 표시됩니까?

Cloud 계정 소유자는 사전 이메일 알림을 받습니다. 적용 가능한 알림 리드 타임은 서비스 및 환경에 따라 다릅니다. Adobe 지원 팀과 예상 알림 및 완료 커뮤니케이션을 확인합니다.

#### 운영 체제 업그레이드를 건너뛰거나 일정을 조정할 수 있습니까?

일상적인 유지 관리가 필요합니다. 제안된 날짜에 충돌이 발생하면 Adobe 지원 센터에 문의하여 다른 일정을 사용할 수 있는지 여부를 논의하십시오. 옵션은 적용 가능한 프로세스에 따라 다르며 보장되지 않습니다.

#### 어떤 패키지가 업데이트됩니까?

보안상의 이유로 Adobe은 특정 패키지 세부 정보를 공유하지 않습니다. 모든 업데이트는 Adobe Commerce 시스템 요구 사항에 따라 유효성이 검사됩니다.

[시스템 요구 사항](https://experienceleague.adobe.com/ko/docs/commerce-operations/installation-guide/system-requirements)을 참조하세요.

### &#x200B;5. 백업 및 복구

#### 서비스 업그레이드를 요청 시 롤백할 수 있습니까?

다운그레이드 또는 롤백은 비표준이며 마지막 수단으로 간주됩니다. Adobe은 위험 및 복구 계획을 평가한 후 기술적으로 실현 가능하고 적절한지 검토하고 지원 티켓을 제출하여 옵션에 대해 논의합니다. 다운그레이드된 데이터베이스 서비스는 비어 있으므로 팀은 고객이 만든 데이터베이스 백업 또는 덤프에서 데이터를 복원해야 합니다. 업그레이드하기 전에 데이터베이스 및 코드 백업을 만들고 유효성을 검사한 다음 Adobe 지원 팀과 함께 유지 관리 모드를 활성화하십시오.

[클라우드의 백업(스냅숏): FAQ](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade)를 참조하세요.

#### 수동 백업은 어떻게 작성합니까?

Starter 및 Pro 통합의 경우 Cloud Console에서 수동 백업을 생성하거나 Cloud CLI에서 스냅샷을 생성합니다. 환경에 대한 [관리자 역할](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/project/user-access)이(가) 있어야 합니다. 수동 백업은 7일 이내에 복원할 수 있습니다.

Pro Staging 및 Production의 경우 별도의 수동 데이터베이스 백업이 필요할 때 데이터베이스 덤프를 만듭니다. 팀은 데이터베이스 덤프를 만들고 복원합니다. Adobe/Platform은 이러한 고객 관리 덤프/복원 작업을 수행하지 않습니다. [데이터베이스 백업](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)을 참조하십시오.

Pro 스테이징 및 프로덕션 클러스터에서 직접 코드를 백업할 수도 있습니다. 아래 명령은 `pub/media`을(를) 제외하고 나열된 응용 프로그램 및 프로젝트 경로에서 `var/support` 아래에 압축된 보관 파일을 만듭니다. 데이터베이스를 백업하지 않습니다. 필요한 경우 별도의 데이터베이스 덤프를 만듭니다. 아카이브에 의존하기 전에 프로젝트에 대해 포함된 경로 및 제외 를 검토하십시오. 터미널에서 명령을 실행하여 포함하거나 제외할 폴더 또는 경로에 대해 해당 명령을 조정합니다.

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

[백업 관리](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/storage/snapshots)를 참조하십시오.

#### 자동 백업에서 복원을 요청하려면 어떻게 해야 합니까?

Pro Staging 또는 Production에서 재해 복구 백업을 사용할 수 있는 경우 Adobe Commerce 지원 사례를 열어 복구를 요청합니다. 프로젝트 ID, 환경, 요청된 백업 날짜 및 시간(UTC), 복구 이유를 포함합니다. Adobe 지원에서 요청을 검토하고 사용 가능한 백업 세부 정보를 확인하고 검색을 조정합니다. 이러한 재해 복구 백업은 검증된 자체 사전 업그레이드 백업을 대체하지 않습니다.

#### 데이터베이스 백업 또는 복원은 얼마나 걸립니까?

데이터베이스 덤프에 필요한 시간은 데이터베이스 크기와 환경에 따라 다릅니다. 사용량이 적은 시간 동안 프로덕션 덤프를 예약하고 완료에 충분한 시간을 허용합니다. 덤프 중에 애플리케이션이 유지 관리 모드로 전환되고 대기열 소비자가 중지되며 cron 작업이 비활성화됩니다. 덤프가 완료될 때까지 이러한 기능을 일시 중지하도록 계획합니다.

적절한 수동 스냅샷 복원의 경우 Experience League은 60GB 데이터베이스의 경우 약 1시간, 200GB를 초과하는 데이터베이스의 경우 5시간 범위의 예제를 제공합니다. 이는 예상 복구 작업이며 보장되지는 않으며 Pro Staging 또는 Production에서 수동 스냅샷 복구를 사용할 수 없습니다.

[데이터베이스 백업](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)을 참조하십시오.

### &#x200B;6. 용량, 스토리지 및 자동 크기 조정

#### 통합 환경이 느립니다. 용량을 늘릴 수 있습니까?

표준 크기의 Pro 통합 환경을 사용하는 경우 Adobe Commerce 지원을 통해 향상된 통합으로 업그레이드를 요청할 수 있습니다.

향상된 통합으로 더 많은 리소스를 얻을 수 있지만 모든 성능 문제가 해결되지는 않을 수 있습니다. 이점은 애플리케이션의 리소스 요구 사항에 따라 다릅니다. 통합 환경 성능 사례에 대해서는 [통합 환경 지침](https://experienceleague.adobe.com/ko/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment)을 참조하십시오.

[통합 환경 개선 요청](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-27242)을 참조하세요.

#### Pro Staging 및 프로덕션의 업사이드는 무엇입니까?

여기에 설명된 업사이즈 프로세스는 Pro Staging 및 프로덕션 클러스터 용량에 적용됩니다. Pro 통합의 경우 위에서 설명한 향상된 통합 요청을 사용합니다. 업사이징은 기존 클러스터의 vCPU와 크기를 증가시키며, 노드를 추가하지 않습니다. Adobe에서 변경 작업을 수행하기 전에 규모가 큰 경우 추가 승인이 필요하므로 시간이 더 걸릴 수 있으므로 가능한 한 빨리 요청을 제출하십시오.

#### 임시 vCPU 증가를 요청하려면 어떻게 합니까?

다음을 포함한 지원 티켓 제출:

- 환경.
- 알고 있는 경우 대상 크기입니다.
- 시작 및 종료 날짜 및 시간(UTC).

Adobe은 증가와 원래 크기로의 복귀를 모두 예약하고 확인을 요청합니다.

#### 휴일이나 계절별 교통체증 정점을 어떻게 대비하나요?

이벤트 훨씬 전에 추가 용량을 요청합니다. UTC로 요청된 대상 용량(vCPU 또는 클러스터 크기, 환경, 요청된 시작 및 종료 날짜 및 시간)과 함께 지원 티켓을 제출합니다. Adobe이 요청을 평가하는 데 도움이 되도록 예상 트래픽 및 이벤트 세부 정보를 포함하십시오. Adobe은 임시 증가를 조정하고 적용한 다음 원래 용량으로의 반환을 예약합니다. 증가에는 사용 허가된 초과 용량이 사용됩니다.

계획된 용량 증가는 P1이 아닌 P2 요청으로 처리됩니다. 증가를 확장해야 하는 경우 기존 종료 날짜에 도달하기 전에 나중 종료 날짜를 요청하십시오.

#### 자동 크기 조절을 활성화하려면 어떻게 합니까?

사용 가능 여부는 아키텍처에 따라 다릅니다.

- **수평 자동 크기 조정**&#x200B;은(는) 웹 노드를 추가하거나 제거합니다. Pro 48 클러스터 이상에서 사용할 수 있는 Scaled Architecture가 필요합니다.
- **세로 자동 크기 조정**&#x200B;은(는) 기존 노드의 크기를 조정합니다. 표준 Pro 및 Scaled Architecture에서 사용할 수 있습니다.

활성화를 요청하려면 연결 이유 **인프라 변경 요청**&#x200B;이 포함된 지원 티켓을 제출하세요. Adobe을 사용하면 로드 테스트를 위해 먼저 스테이징에서 자동 크기 조절을 활성화한 다음 합의한 날짜 및 시간에 프로덕션에서 자동 크기 조절을 활성화합니다.

자동 크기 조정이 활성화되면 서비스 노드 IP에서 아웃바운드 트래픽이 발생합니다. 그에 따라 서드파티 허용 목록을 업데이트합니다. 트래픽이 많은 계획된 이벤트 전에 용량을 계속 요청하십시오.

[크기 조정된 아키텍처](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) 및 [자동 크기 조정](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/architecture/autoscaling)을 참조하세요.

#### 수평 자동 크기 조정 기능의 소요 시간 및 크기 조정 트리거는 무엇입니까?

수평 자동 크기 조정에는 Pro 48 클러스터 이상에서 사용할 수 있는 크기 조정된 아키텍처가 필요합니다. Adobe Commerce 지원을 통해 활성화를 요청합니다.

지원 기간은 일반적으로 영업일 기준 1~2일 정도 소요됩니다. Adobe은 먼저 로드 테스트를 위해 스테이징에서 이를 활성화한 다음 사용자와 함께 프로덕션 활성화를 조정합니다.

활성화한 후:

- **추가된 노드:** 모든 활성 웹 노드의 CPU/코어가 1분 동안 75% 용량이며 트래픽이 5분 연속 20% 증가하고 있습니다.
- **제거된 노드:** 모든 활성 웹 노드의 CPU/코어가 60%에서 20분 동안 로드됩니다. 노드는 추가된 순서대로 제거됩니다.

배율 조정 이벤트가 트리거된 직후에 새 노드를 사용할 수 없습니다. 계획된 트래픽 피크의 경우 자동 크기 조절에 의존하지 않고 이벤트 전에 용량을 요청하여 반응하십시오.

#### 디스크 또는 데이터베이스 저장소를 늘리려면 어떻게 해야 합니까?

요청 프로세스는 환경에 따라 다릅니다.

- **Pro 스테이징 및 프로덕션:** 환경, 서비스(예: MySQL) 및 필요한 추가 저장소와 함께 지원 티켓을 제출합니다.
- **통합 및 시작:** 디스크 할당은 프로젝트 구성에서 관리됩니다.

먼저 계약된 스토리지를 확인합니다.

- **계약된 할당 내에서** 더 이상 승인이 필요하지 않습니다.
- **약정된 할당 초과:** 추가 비용이 적용되며 계정 팀이 증가 승인을 도와야 합니다.

연속적인 디스크 증가는 AWS 쿨다운 기간이 적용될 수 있습니다. 추가적인 증가를 요청하기 전에 Adobe 지원 팀에 타이밍을 확인하십시오.

[디스크 공간 관리](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space)를 참조하십시오.

### &#x200B;7. 도메인 및 인증서

#### 도메인을 추가하려면 어떻게 합니까?

도메인 이름 및 환경과 함께 지원 티켓을 제출합니다. 프로덕션의 경우 날짜, 시간 및 시간대에 동의하고 이전 도메인이 롤백을 위해 활성 상태를 유지해야 하는지 여부를 지정합니다.

Adobe이 도메인을 추가한 후 각 호스트 이름에 필요한 레코드 유형으로 DNS를 구성합니다. 동일한 호스트 이름에 두 가지 레코드 유형이 필요하지 않습니다.

- **하위 도메인(예: `www.example.com`:**)에서 `prod.magentocloud.map.fastly.net`을 가리키는 CNAME 레코드를 사용합니다.
- **Apex 또는 루트 도메인(예: `example.com`:**)에서 `151.101.1.124`, `151.101.65.124`, `151.101.129.124` 및 `151.101.193.124`을(를) 가리키는 A 레코드를 사용합니다.

Apex 도메인과 하위 도메인을 모두 구성하는 경우 각각에 대한 적절한 레코드를 구성합니다. DNS 영역에 제한적인 CAA 정책이 있는 경우 Let&#39;s Encrypt가 인증서를 발급하도록 허용해야 합니다.

[시작 검사 목록](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/launch/checklist)을 참조하세요.

#### SSL 인증서 프로비저닝은 얼마나 걸립니까?

Adobe은 Pro 스테이징, Pro 프로덕션 및 Starter 프로덕션 환경에 대해 도메인 유효성이 확인된 Let&#39;s Encrypt 인증서를 제공합니다. 필요한 DNS 레코드를 배치한 후 도메인 유효성 검사 및 인증서 프로비저닝은 최대 12시간이 걸릴 수 있습니다. Adobe은 실행 며칠 전에 DNS 업데이트를 완료할 것을 권장합니다.

아직 라이브가 아닌 프로덕션 도메인의 경우 Adobe 지원에서 ACME 챌린지 CNAME 레코드를 요청하고 이를 DNS에 미리 추가합니다. 이를 통해 Adobe은 라이브 트래픽을 프로덕션 도메인으로 라우팅하기 전에 도메인 소유권을 확인하고 인증서를 준비할 수 있습니다. 지원을 통해 최종 DNS 변경 및 시작 타이밍을 조정하고 프로덕션 트래픽을 전달하기 전에 인증서 준비 상태를 확인합니다.

인증서 유효성 검사가 실패하면 DNS 레코드가 Adobe에서 제공한 값과 일치하는지 확인하십시오. DNS 영역에 제한적인 CAA 정책이 있는 경우 Let&#39;s Encrypt가 허용되는지 확인합니다.

[SSL(TLS) 인증서 FAQ](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq)를 참조하십시오.

#### 나만의 SSL 인증서를 사용할 수 있습니까?

예. 도메인에 대한 CSR을 사용하여 SSL 공급업체로부터 인증서를 받습니다.

SFTP를 통해 `var/ssl`과(와) 같이 웹에 액세스할 수 없는 서버 폴더에 인증서 파일을 업로드하고 지원 티켓에 파일 경로를 제공합니다.

티켓에 인증서 파일을 첨부하지 마십시오. 티켓에 첨부된 파일은 손상된 것으로 간주됩니다.

- **설치:** 대개 영업일 기준으로 약 1일 이내에 계획된 다운타임 없이 설치됩니다.
- **갱신:** 만료 전 30일 이상 전에 갱신합니다. 그렇지 않으면 Adobe의 자동화는 사용자 정의 인증서를 Let&#39;s Encrypt 인증서로 대체합니다.
- **와일드카드 인증서:**&#x200B;은(는) 사용자 정의 인증서로만 지원됩니다.

[사용자 지정 SSL 인증서 만료 정보](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information)를 참조하세요.

### &#x200B;8. 액세스 및 연결

#### 읽기 전용 데이터베이스 사용자를 얻을 수 있습니까?

예. Pro Staging 및 프로덕션용 환경 및 사용 의도와 함께 지원 티켓을 제출합니다.

#### 세 번째 파티 의 아웃바운드 IP 주소는 어디에서 찾을 수 있습니까?

환경에 따라 다릅니다. 통합의 경우 [지역 IP 주소](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses)에서 게시된 지역 IP 주소를 사용하십시오. Pro 스테이징 및 프로덕션의 경우, 아웃바운드 트래픽은 프로젝트 아키텍처에 따라 코어 또는 서비스 노드를 통한 노드 주소 또는 NAT 기반 이그레스를 사용할 수 있습니다. 타사 허용 목록을 업데이트하기 전에 Adobe 지원에 환경에 적용할 수 있는 아웃바운드 IP 주소를 확인하십시오. 자동 크기 조정이 활성화된 경우 서비스 노드 IP도 필요한지 확인합니다. 도움이 필요한 경우 지원 사례를 엽니다.

#### 관리자에서 403 오류가 발생하는 이유는 무엇입니까?

403 Forbidden 응답은 요청이 인식되었지만 액세스가 거부되었음을 의미합니다. 상태만으로는 요청을 거부한 계층을 식별하지 않습니다. 가능한 소스에는 애플리케이션, 인증 또는 권한 부여 제어, CDN/WAF 규칙 또는 다른 플랫폼 계층이 포함됩니다. Fastly ACL 문제의 증거로 상태만 다루지 마십시오. 원인이 불분명한 경우 환경, 영향을 받는 URL, 요청 시간 및 요청 또는 상관 관계 ID가 포함된 지원 사례를 제출합니다.

#### AWS PrivateLink를 설정하려면 어떻게 합니까?

프로젝트 ID, AWS 계정 ID, 끝점 서비스 이름 및 필요한 포트(예: MySQL용 3306)로 지원 티켓을 제출합니다. Adobe과 팀이 각각 연결의 한 측면을 완료한 다음 보류 중인 연결을 수락합니다. 일반적으로 설치하는 데 며칠이 소요됩니다. 필수 구성 요소 및 설정 세부 정보는 [PrivateLink 서비스](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/privatelink-service)를 참조하십시오.

#### New Relic 액세스 권한을 얻으려면 어떻게 해야 합니까?

프로젝트의 New Relic 계정 소유자는 액세스 권한을 부여합니다. 클라우드 프로젝트에 추가되어도 New Relic 액세스가 자동으로 제공되지 않습니다.

New Relic의 **관리** > **사용자 관리**&#x200B;에서 계정 소유자에게 추가하도록 요청하세요.

- **여러 계정:** 계정 전환기를 사용하여 올바른 계정을 선택합니다. 로그인할 때 [여러 개의 계정을 찾았습니다](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet을 찾을 수 없음:** 앱을 사용하도록 설정하지 않았거나 사용자에게 기본 액세스만 있을 수 있습니다.
- **프로젝트가 구성되지 않았거나 계정 소유자가 액세스할 수 없습니다.** Adobe 고객 기술 관리자(CTA)에 문의하거나 지원 티켓을 제출하여 구성 지원을 받으십시오.

[Adobe Commerce Cloud 프로젝트에서 New Relic에 액세스할 수 없음](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account)을 참조하십시오.

#### sudo 또는 root 액세스 또는 서버 암호를 얻을 수 있습니까?

아니요. 클라우드 환경은 관리되는 인프라이며 프로젝트 사용자의 권한으로 액세스가 제한됩니다. 작업에 높은 수준의 액세스가 필요한 경우 이를 설명하는 지원 티켓을 제출하면 Adobe에서 지원되는 접근 방식에 대해 조언을 줄 수 있습니다.

#### 프로젝트 사용자가 없는 서드파티가 SSH 액세스 권한을 받을 수 있습니까?

아니요. SSH 액세스에는 환경에서 역할을 가진 프로젝트 사용자가 필요합니다. 공급업체가 파일만 전송해야 하는 경우 sFTP를 사용합니다.

[보안 연결](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/develop/secure-connections)을 참조하세요.

#### SSH로 연결할 수 없는 이유는 무엇입니까?

사용자가 해당 환경에서 역할을 사용하여 프로젝트에 추가되고 다단계 인증이 설정되어 있는지 확인하십시오. SSH 키 또는 사용자를 추가한 경우 환경을 다시 배포합니다.

사용자 또는 SSH 키를 추가한 후 [SSH 액세스 거부됨](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-34043)을(를) 참조하십시오.

### &#x200B;9. 이메일(SendGrid)

#### 내 도메인에 대해 이메일 전송을 설정하려면 어떻게 합니까?

전송 도메인 및 &quot;보낸 사람&quot; 주소가 있는 지원 티켓을 제출합니다. Pro Staging 및 프로덕션의 경우 Adobe에서 추가할 DNS 레코드(DKIM 및 SPF)를 제공합니다. 각 환경에는 자체 레코드가 필요합니다.

#### 이메일이 도착하지 않습니다. 무엇을 확인해야 합니까?

통합 및 스타터 스테이징의 경우 Cloud Console의 **발신 이메일 활성화** 설정을 사용합니다. 프로젝트를 열고 **환경**&#x200B;으로 이동하고 환경을 선택한 다음 **환경 구성**&#x200B;을 열고 토글을 확인합니다. 이 설정은 발신 전자 메일이 기본적으로 활성화되는 Pro Staging 또는 프로덕션을 제어하지 않습니다. 클라우드 콘솔은 실제 상태를 반영하지 않을 수 있습니다. Pro 상태를 확인해야 하는 경우 Adobe Commerce 지원에 문의하십시오. [발신 전자 메일 구성](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/project/outgoing-emails)을 참조하세요. 보낸 사람 주소가 사용자가 소유한 도메인을 사용하며 보낸 사람 도메인의 DNS 레코드가 올바르게 구성되어 있는지 확인합니다. Pro Staging 및 프로덕션의 경우, 지원에서 제공한 모든 SendGrid 인증 레코드가 DNS에 게시되었는지 확인합니다.

환경에서 제어할 수 있는 테스트 메시지 하나를 확인할 수 있는 주소로 보낸 다음 받은 편지함 및 스팸 폴더를 검토합니다.

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

Pro 환경에서 최대 SendGrid 크레딧이 초과되었음을 명시적으로 나타내는 메시지를 포함하여 `/var/log/mail.log`에 게재 오류가 있는지 검사합니다. 애플리케이션에서 성공적으로 보내도 받은 편지함 게재가 확인되지 않습니다.

문제가 계속되면 환경, 영향을 받는 수신자 주소, 메시지 제목 및 대략적인 전송 시간과 함께 지원 티켓을 제출하십시오. 지원에서 최근 30일 동안의 SendGrid 활동 로그를 검토할 수 있습니다.

[SendGrid 전자 메일 서비스](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/project/sendgrid) 및 [발신 전자 메일 구성](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/project/outgoing-emails)을 참조하십시오.

#### 지난 30일 동안의 이메일 로그를 받을 수 있습니까?

예. 환경 및 날짜 범위가 포함된 지원 티켓을 제출합니다. Adobe 지원은 메일 로그를 추출하여 사용자와 공유합니다.

#### SendGrid 크레딧을 재설정 또는 늘릴 수 있습니까?

**통합 및 스테이징**

게시된 월별 임계값은 통합 및 스테이징 분기에 대한 12,000개의 이메일입니다. 크레딧은 매월 1일에 자동으로 갱신됩니다. 스테이징 크레딧을 늘릴 수 없습니다.

**프로덕션**

판매자의 신뢰도가 95% 이상을 유지하는 동안 생산에는 엄격한 월별 상한선이 없습니다. 기본 일일 할당은 12,000개의 이메일이며 최근 전송 볼륨에 따라 증가할 수 있습니다. 크레딧이 초과되어 프로덕션 이메일이 거부된 경우 `/var/log/mail.log`에서 오류가 발생한 지원 티켓을 제출하고 증액을 요청하십시오. 승인은 보낸 사람의 신뢰도와 크레딧 초과의 원인을 해결하는 데 따라 달라집니다.

**메시지 크기:** 메시지는 총 30MB로 제한됩니다. 첨부 파일을 10MB 미만으로 유지합니다.

[SendGrid 크레딧이 초과되면 전송되지 않은 전자 메일](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-25701), [SendGrid 파일 제한](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation), [스팸으로 가는 전자 메일](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-27596)을 참조하십시오.

### &#x200B;10. 자격 증명 및 배포

#### 데이터베이스 암호 또는 Fastly API 토큰을 어떻게 회전합니까?

**계획된 순환**

최소 48시간 전에 변경을 요청하고 UTC로 선호하는 시간을 제공합니다. 합의된 시간에 팀은 유지 관리를 위해 환경을 준비하고 사례에 대한 준비 상태를 확인합니다. Adobe이 자격 증명을 회전한 후 필요한 배포 및 빠른 관리 구성 업데이트를 완료합니다.

**손상된 것으로 의심됨**

Adobe 지원 팀에 즉시 알리고 사례를 긴급으로 표시합니다. Adobe은 계획된 48시간 알림 없이 가능한 한 빨리 자격 증명을 회전할 것입니다.

#### 내 배포가 중단되거나 사이트가 유지 관리 모드에 있습니다. 어떻게 해야 합니까?

아직 실행 중인 배포는 새 배포를 차단할 수 있으며 &quot;다른 활동이 완료될 때까지 대기 중&quot;이 표시될 수 있습니다. Cloud Console에서 배포 로그 및 현재 활동을 확인합니다. Cloud Console을 통해 활동을 취소할 수 없는 경우 활동 ID 및 관련 오류 세부 정보가 포함된 지원 티켓을 제출합니다. 배포가 중단된 상태이거나 환경에서 계획된 유지 관리를 보고하는 경우 지원에 지침이 필요합니다. 몇 가지 문제로 인해 배포가 중단될 수 있으므로 특정 모듈이나 유지 관리 상태를 가정하지 않고 배포 로그 및 활동 세부 정보를 사용하여 진단을 안내합니다.

#### cron 작업을 비활성화하려면 어떻게 해야 합니까?

리인덱싱과 같은 유지 관리 작업 전에 다음을 실행합니다.

```bash
vendor/bin/ece-tools cron:disable
```

완료되면 다음을 실행합니다.

```bash
vendor/bin/ece-tools cron:enable
```

[Crons 속성](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property)을 참조하세요.

### &#x200B;11. 지원 받기

#### 종료된 케이스를 다시 여는 방법은 무엇입니까?

폐쇄 후 14일 이내에 이 건에 대해 회신하십시오.

#### 언제 사건이 종결될 수 있습니까?

지원 팀은 통보된 기한까지 응답하지 않을 경우 후속 시도 후 케이스를 닫을 수 있습니다. 시기는 사례 컨텍스트와 귀하와 합의한 다음 단계에 따라 다릅니다. 이는 자동 케이스 종료 프로세스와는 별도입니다. 타임라인은 적용 가능한 케이스 프로세스에 따라 다르므로 범용 3일 클로저 타이머를 가정하지 마십시오.

#### 계획된 유지 관리에 대한 알림을 받으려면 어떻게 해야 합니까?

[status.adobe.com](https://status.adobe.com/ko-kr/help/proactivesubscriptions)에서 사전 알림을 구독하고 Adobe Commerce을 선택하십시오.
