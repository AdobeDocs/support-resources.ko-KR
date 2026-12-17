---
title: 페더레이션 게스트 액세스
description: Adobe Admin Console의 Federated Guest Access에 대해 알아봅니다. 직원과 동일한 SSO 및 보안 제어를 사용하여 외부 파트너를 페더레이션 사용자로 온보딩합니다.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# 페더레이션 게스트 액세스

Federated Guest Access를 통해 기업 관리자는 Adobe Admin Console에서 내부 직원에게 적용되는 동일한 SSO 및 보안 표준을 사용하여 외부 에이전시, 공급업체 및 컨설팅 인력을 온보딩할 수 있습니다.

>[ !I중요]
>
>페더레이션 게스트 액세스는 Adobe에서 직접 Enterprise Plan을 구입하고 하나 이상의 Active Federated Directory가 있는 조직만 사용할 수 있습니다. 조직이 이러한 기준을 충족하지만 Admin Console에 기능이 없는 경우 [Adobe 지원](https://adminconsole.adobe.com/support)에 문의하십시오.

## 개요

Federated ID 사용자를 만들려면 이전에 이메일 도메인에 대한 소유권이 필요했습니다. 이 요구 사항으로 인해 요청할 수 없는 개인 이메일 도메인과 다른 조직에서 요구하는 도메인을 포함하여 외부 도메인에서 사용자의 온보딩을 차단했습니다.

Federated Guest 액세스를 통해 관리자는 이메일 주소를 사용하는 사용자를 조직의 Federated User로 추가할 수 있습니다. 그런 다음 SSO는 내부 직원 및 외부 파트너에 대해 동일한 방식으로 시행됩니다. 이 기능은 제한된 제품 세트를 지원합니다. [지원되는 제품](#supported-products)을 참조하세요.

## 지원되는 제품

페더레이션 게스트에는 다음 제품만 할당할 수 있습니다.

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

페더레이션 게스트 [에 다른 제품을 할당하면 라이선스를 사용하지 않고](https://helpx.adobe.com/kr/business/enterprise/products-entitlements/manage-products/assign-products.html)할 수 없습니다. 외부 파트너에게 다른 제품을 제공하려면 적절한 라이선스 권한을 제공하는 [대체 온보딩 방법](https://helpx.adobe.com/kr/business/enterprise/users/users-and-groups/manage-users-individually.html)을 사용하십시오.

## Federated Guest Access의 이점

Federated Guest Access는 다음과 같은 이점을 제공합니다.

- **원활한 공동 작업** 외부 파트너는 마찰 없이 Adobe 도구에 액세스할 수 있습니다.
- **통합 보안.** 관리자는 모든 사용자에 대해 일관된 SSO 및 인증 정책을 적용합니다.
- **운영 효율성** 온보딩 공급업체에 대한 해결 방법은 더 이상 필요하지 않습니다.
- **제어된 액세스.** 페더레이션 게스트 계정은 내부 계정에서 격리되므로 권한과 자산은 별도로 유지됩니다.

## 비즈니스 시나리오 및 사용 사례

연합 게스트 액세스는 에이전시와 함께 일하는 마케팅 팀, 컨설턴트를 고용하는 IT 부서, 조직 간에 공동 작업하는 회사와 같이 외부 전문 지식에 의존하는 조직에 적합합니다.

짧은 프로젝트를 위해 회사에 입사하는 vendor.com 의 계약자를 고려하십시오. 이전에는 계약자 사용자가 관리하는 기존 연합 계정을 통해서만 계약자를 온보딩할 수 있었습니다. Federated Guest 액세스를 통해 회사는 자체 디렉터리에 계약자를 Federated Guest로 추가합니다. 계약자는 회사 도메인의 이메일 주소 없이 회사 SSO를 통해 로그인하여 Workfront 또는 AEM Assets과 같은 앱을 사용합니다.

게스트 계정은 고용주 계정과 독립적이며, 별도의 자격 및 자산을 보유합니다. 계약자는 계정 전환기를 사용하여 두 계정 간에 전환할 수 있습니다. 각 스위치는 로그아웃한 후 다른 계정의 로그인 방법으로 다시 인증해야 합니다. 어느 조직도 상대방의 계정을 볼 수 없으며, 고용주는 어떠한 변경도 할 필요가 없다.

## 페더레이션 게스트 계정

페더레이션 게스트는 엔터프라이즈가 소유하거나 주장하지 않는 이메일 도메인을 지원하는 Federated ID 계정 유형의 변형입니다. 관리자는 외부 파트너를 페더레이션 디렉터리에 온보딩하고 조직 ID 공급자(IdP)를 통해 인증할 수 있습니다.

각 Federated Guest 계정의 범위는 해당 계정을 만든 조직으로 지정되며 자체 자격, 에셋 및 페더레이션이 있습니다. 다른 조직에서 동일한 이메일 주소를 사용하는 다른 계정과 별도로 유지됩니다.

## 도메인 관리

관리자는 [Admin Console](https://adminconsole.adobe.com/)의 **[!UICONTROL 게스트 도메인]** 탭에서 외부 도메인을 추가합니다. 게스트 도메인은 소유권 증명이 필요하지 않으며, 청구 가능 도메인과 청구 불가능 도메인을 모두 추가할 수 있습니다. 요청된 도메인의 소유자는 다른 조직에서 해당 도메인을 게스트 도메인으로 사용할 수 있는지 여부를 제어합니다.

기본적으로 모든 요청된 도메인이 게스트 도메인 사용을 허용합니다. 도메인 소유자가 사용을 차단하면 다른 조직은 도메인을 게스트 도메인으로 추가하거나 이 도메인으로 새 페더레이션 게스트를 만들 수 없습니다. 해당 도메인의 기존 페더레이션 게스트는 소유자가 다시 사용을 허용할 때까지 로그인할 수 없습니다.

### 게스트 도메인 추가

게스트 도메인을 페더레이션 디렉터리에 추가하면 해당 도메인의 사용자는 페더레이션 게스트로 온보딩될 수 있습니다.

1. [Admin Console](https://adminconsole.adobe.com/)에 로그인하고 **[!UICONTROL 설정]**(으)로 이동합니다.
1. **[!UICONTROL 디렉터리]** 목록에서 게스트 도메인을 추가할 디렉터리를 엽니다.
1. **[!UICONTROL 게스트 도메인]** 탭을 열고 도메인을 추가합니다.

### 게스트 도메인 사용 검토

도메인 소유자는 요구한 도메인을 게스트 도메인으로 사용하는 조직을 볼 수 있습니다. 게스트 도메인 사용은 도메인 소유권이나 소유자 사용자에게 영향을 주지 않습니다.

요구한 도메인을 게스트 도메인으로 사용하는 조직을 보려면 다음 작업을 수행하십시오.

1. [Admin Console](https://adminconsole.adobe.com/)에 로그인하고 **[!UICONTROL 설정]** > **[!UICONTROL ID 설정]**(으)로 이동합니다.
1. **[!UICONTROL 도메인]** 탭을 엽니다.
1. **[!UICONTROL 추가 옵션(...)]**&#x200B;을 선택한 다음 **[!UICONTROL Federated Guest Access 보고서 다운로드]**&#x200B;를 선택합니다.

### 게스트 도메인 사용 차단 또는 허용

모든 조직에서 요청된 도메인을 게스트 도메인으로 사용하지 못하도록 차단하거나 허용하려면 [Adobe 지원](https://adminconsole.adobe.com/support)에 문의하세요. Adobe은 도메인별 변경 사항을 적용합니다.

블록 후에는 어떤 조직도 도메인을 게스트 도메인으로 추가할 수 없습니다. 이미 도메인을 추가한 조직은 해당 도메인을 액세스할 수 없으며 해당 도메인의 기존 페더레이션 게스트는 로그인할 수 없습니다.

## 보안 및 보호

IdP는 신뢰할 수 있는 소스로 유지됩니다. 페더레이션 게스트로 온보딩되려면 먼저 외부 파트너에게 조직 IdP에 계정이 이미 있어야 합니다. 이렇게 하면 직원이 Federated ID 사용자로 온보딩되는 방식이 미러링됩니다.

첫 번째 로그인 전에 각 페더레이션 게스트는 1회 확인을 완료합니다. Adobe이 게스트 이메일 주소에 인증 코드를 보내고 게스트가 초대 조직 가입에 대해 검토하고 동의합니다. 플로우를 완료하지 않은 게스트는 처음 로그인할 때 로그인하라는 메시지가 표시됩니다.

## 관리자 경험

Federated guest 온보딩 일반 Federated Users 온보딩 미러:

- Admin Console에서 **도메인 설정:** 관리자 [게스트 도메인 구성](https://helpx.adobe.com/kr/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html).
- **사용자 추가:** 페더레이션 게스트는 일반 페더레이션 사용자와 같은 방식으로 추가됩니다.
- **제품 할당:** 제품은 같은 방식으로 [할당](https://helpx.adobe.com/kr/business/enterprise/products-entitlements/manage-products/assign-products.html)되지만 [지원되는 제품](#supported-products)만 할당할 수 있습니다. Photoshop과 같이 지원되지 않는 제품은 라이센스를 사용하지 않고 실패합니다.
- **공동 작업 초대 보내기:** 초대 전자 메일에는 자산 또는 인스턴스를 소유한 조직의 이름이 포함되어 있으므로 사용자가 프로필 또는 계정을 전환할 때 혼동을 줄일 수 있습니다.

Federated Guest의 로그인 환경을 보다 쉽게 만들려면 디렉터리별 로그인 링크를 제공하는 것이 좋습니다. Admin Console에서 로그인 링크를 찾을 수 있습니다.

1. [Admin Console](https://adminconsole.adobe.com/)에 로그인하고 **[!UICONTROL 설정]** > **[!UICONTROL ID 설정]**(으)로 이동합니다.
1. **[!UICONTROL 게스트 도메인]** 탭을 엽니다.
1. 페더레이션 게스트와 공유할 로그인 링크를 복사합니다.

디렉터리의 모든 사용자는 Federated Guest인지 여부에 관계없이 이러한 로그인 링크를 사용할 수 있습니다.

## 최종 사용자 경험

처음 로그인할 때 페더레이션 게스트는 이메일 주소를 확인하고 초대 조직에 가입하는 데 동의합니다. 이후 IdP 시작 로그인을 포함하여 직원과 같이 초대하는 회사의 IdP를 통해 로그인합니다.

표준 Adobe 로그인 페이지에 이메일 주소를 입력하면 페더레이션 게스트 계정이 열리지 않습니다. 대신 [IdP로 시작한 로그인](https://helpx.adobe.com/kr/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html) 또는 관리자의 로그인 링크를 사용하십시오.

하나의 이메일 주소가 여러 Adobe 계정에 연결되어 있으면 계정 전환기는 로그인 후 모든 이메일 주소를 나열합니다. 프로필 전환과 달리 계정을 전환하려면 각 계정이 자체 페더레이션 또는 인증 방법을 가지고 있으므로 재인증이 필요합니다.

## Global Admin Console 계층

페더레이션 게스트 액세스가 활성화된 조직만 게스트 도메인을 추가할 수 있습니다. 상위 조직에서 추가한 게스트 도메인은 계층의 모든 하위 조직에 표시됩니다. 소유 조직은 다른 요청된 도메인처럼 도메인을 사용하기 위해 계층 구조의 다른 조직과 트러스트 관계를 형성할 수 있습니다.

계층 구조의 한 디렉터리만 주어진 게스트 도메인을 추가할 수 있습니다. 계층 외부의 조직은 트러스트 관계가 있어도 이러한 게스트 도메인을 보거나 사용할 수 없으며, 해당 사용자는 Adobe 또는 도메인 소유자가 관리하는 비즈니스 ID로 추가됩니다. 동일한 이메일 주소가 여러 조직에 등록되면 별도의 Federated Guest 계정이 생성되므로 사용자는 계정 간에 전환해야 합니다.

## 자주 묻는 질문

**게스트 도메인 탭이 표시되지 않는 이유는 무엇입니까?**

**[!UICONTROL 게스트 도메인]** 탭이 표시되지 않는 경우 조직에서 Federated Guest 액세스를 사용할 수 없습니다. 자격을 얻으려면 Adobe 및 하나 이상의 Active Federated Directory에서 직접 구입한 Enterprise 플랜이 있어야 합니다. 이러한 기준을 충족하지만 탭이 표시되지 않는 경우 [Adobe 지원](https://adminconsole.adobe.com/support)에 문의하여 활성화를 요청하십시오.

**게스트 도메인 탭이 표시되지만 원하는 도메인을 추가할 수 없습니다. 문제가 있습니까?**

추가하려는 외부 도메인은 다음을 포함한 몇 가지 이유로 인해 게스트 도메인 추가 프로세스 중에 실패할 수 있습니다.

* 도메인 소유자가 해당 도메인에 대한 게스트 액세스를 차단했습니다.
* 도메인이 조직 내 디렉터리에 이미 게스트 도메인으로 추가되었습니다.
* 도메인이 이미 Global Admin Console 계층의 다른 조직에 의해 게스트 도메인으로 추가되었습니다.
* 도메인이 잘못되었거나 불완전합니다.

**외부 파트너를 조직에 이미 추가한 경우 어떻게 해야 합니까?**

이미 조직에 외부 파트너를 온보딩한 경우 새로운 페더레이션 게스트 계정을 만들지 말고 해당 계정을 업데이트하십시오. 이를 통해 자산 또는 데이터 손실을 방지할 수 있습니다.

원래 이메일 주소를 사용하여 외부 파트너를 추가한 경우 인증 계정을 업데이트해야 합니다. [사용자 ID 유형 변경](https://helpx.adobe.com/kr/business/enterprise/manage-users/switch-user-identity.html)을 참조하십시오.

청구한 도메인이 있는 다른 이메일 주소 아래에 외부 파트너를 Federated ID으로 추가한 경우 이메일 주소를 업데이트해야 합니다. 자세한 내용은 [사용자 세부 정보 편집](https://helpx.adobe.com/kr/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html)을 참조하세요.

**페더레이션 게스트에 대한 제품 할당이 실패한 이유는 무엇입니까?**

[지원되는 제품](#supported-products)만 페더레이션 게스트에 할당할 수 있습니다. 다른 제품 할당으로 인해 페더레이션 게스트의 **[!UICONTROL 액세스 권한 없음]** 프로비전 상태가 발생합니다.

사용자 전체의 전체 프로비저닝 상태를 검토하려면 라이선스 상태 보고서를 다운로드하십시오.

1. [Adobe Admin Console](https://adminconsole.adobe.com/)에 로그인하고 **[!UICONTROL 사용자]**(으)로 이동합니다.
1. **[!UICONTROL 추가 옵션(...)]**&#x200B;을 선택한 다음 **[!UICONTROL 라이선스 상태 보고서]**&#x200B;를 선택하십시오.

**내 게스트 도메인의 액세스 권한이 도메인 소유자에 의해 해지되었습니다. 어떻게 됩니까?**

* 도메인 소유자가 요청한 도메인에 대한 게스트 도메인 액세스를 차단하면 더 이상 Federated 게스트 액세스에 해당 게스트 도메인을 사용할 수 없습니다.
* 해당 게스트 도메인으로 새 페더레이션 게스트를 추가할 수 없습니다.
* 해당 게스트 도메인을 사용하는 기존 페더레이션 게스트는 *해지된 페더레이션 게스트* 상태에 있습니다. 이 상태에서는 해지된 페더레이션 게스트의 계정 로그인이 차단됩니다. 이전에 할당된 모든 권한은 **[!UICONTROL 액세스 권한 없음]** 프로비전 상태에 있습니다.
* 도메인 소유자가 게스트 도메인 액세스를 복원하면 이전에 해지된 페더레이션 게스트가 다시 활성화됩니다. 각 페더레이션 게스트는 한 번 더 로그인할 수 있으며, 권한 제공 상태가 **[!UICONTROL 완료됨]**(으)로 업데이트되어 할당된 제품을 계속 사용할 수 있습니다.

**UMAPI를 사용하여 페더레이션 게스트를 관리할 수 있습니까?**

예, 기존의 모든 사용자 관리 기능이 페더레이션 게스트에 적용됩니다. 사용자가 페더레이션 게스트인지 확인하려면 요청에 `federatedGuestInfo=true`을(를) 추가하고 이 추가 세부 정보를 가져오도록 옵트인하십시오.

**페더레이션 게스트지만 페더레이션 게스트 계정에 로그인할 수 없습니다.**

Federated Guest 계정에 로그인하려면 먼저 일회성 확인 플로우를 완료해야 합니다.

표준 Adobe 로그인 페이지에서 직접 이메일을 입력하여 연결된 게스트 계정에 액세스할 수 없습니다. 대신 다음 방법 중 하나를 사용하십시오.

* 조직의 IdP 포털 또는 인트라넷(관리자가 설정한 경우)을 통해
* 관리자가 제공한 로그인 링크 사용
* 이메일에 연결된 다른 계정(비즈니스/개인)에 로그인한 다음 계정 전환기를 사용하여 Federated Guest 계정에 로그인합니다

**도메인 소유자이며 다른 사람이 내가 요구한 도메인을 게스트 도메인으로 사용하지 않았으면 합니다.**

[Adobe 지원](https://adminconsole.adobe.com/support)에 문의하십시오. Adobe은 사용자를 대신하여 설정을 업데이트하며 변경 사항은 도메인별로 적용됩니다.
