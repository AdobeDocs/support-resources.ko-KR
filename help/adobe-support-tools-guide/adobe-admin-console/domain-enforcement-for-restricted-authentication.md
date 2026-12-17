---
title: 제한된 인증에 대한 도메인 적용
description: Adobe Admin Console의 도메인 집행에 대해 알아봅니다. 조직 이메일 도메인을 ID 공급자로 제한하고 개인 Adobe ID 생성을 방지합니다.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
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
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# 제한된 인증에 대한 도메인 적용

도메인 집행은 조직 이메일 주소를 조직이 Adobe Admin Console에서 관리하는 ID 시스템으로 제한합니다. 도메인 집행을 통해 관리자는 사용자가 작업 이메일을 사용하여 개인 Adobe ID 계정을 생성하지 못하도록 할 수 있으므로, 조직에 더 많은 제어 및 가시성을 제공하고 보안 위험을 줄일 수 있습니다.

## 도메인 제한의 이점

도메인 적용은 다음과 같은 몇 가지 이점을 제공합니다.

- **새 Adobe ID 계정 만들기 차단:** 회사 전자 메일을 사용하는 개인 계정을 제한합니다.
- **일관된 로그인 워크플로 만들기:** 조직의 ID 공급자를 통해 모든 로그인을 보냅니다.
- **사용자 계정 및 프로필 제한:** 섀도 및 중복 계정을 제거합니다.
- **최종 사용자 간의 공동 작업 개선:** 관리 환경 내에서 자산 공유 유지
- **개인적인 용도로 소프트웨어 구매 차단:** 회사 전자 메일로 무단으로 구매하는 것을 중지합니다.

## 도메인 적용 관리

새로 생성된 Enterprise 및 Federated 디렉터리에 대해 도메인 적용은 기본적으로 켜져 있습니다. 관리자는 도메인 적용을 사용하여 다음을 수행할 수 있습니다.

- 조직 소유 도메인에서 Adobe ID 계정 만들기를 제한합니다.
- 기존 Adobe ID 사용자를 라이선스 및 스토리지 액세스를 위한 보안 로그인이 필요한 Enterprise ID 또는 Federated ID 계정으로 이동합니다.
- 강제 도메인에 대한 Adobe ID 계정이 있는 사용자에 대한 보고서를 생성합니다.
- 기존 Adobe ID 계정이 개인 이메일 주소로 변경되어야 합니다.

## 도메인 적용 모범 사례

조직의 인증 및 보안 요구 사항과 일치하도록 도메인 및 디렉터리를 구성합니다.

**도메인을 디렉터리에 연결:** 도메인의 사용자가 계정을 만들거나 개인 용도로 조직 전자 메일을 사용하지 못하도록 하려면 [도메인 적용이 활성화된 디렉터리에 연결](https://helpx.adobe.com/kr/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)합니다.

**다른 디렉터리로 도메인 전송:** 하나 이상의 도메인에서 조직 전자 메일을 개인적으로 사용할 수 있도록 하려면 [도메인을 하나의 대상 디렉터리로 전송](https://helpx.adobe.com/kr/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html)한 다음 해당 디렉터리에 대한 도메인 적용을 끕니다.

**자동 계정 만들기 허용:** 사용자가 전자 메일 주소로만 Federated ID을 만들 수 있도록 하려면 도메인 적용과 [자동 계정 만들기](https://helpx.adobe.com/kr/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html)를 모두 사용하도록 설정하십시오.
