---
title: "보안 사고 분석 ① VMware vCenter 제로데이 (CVE-2026-123890)"
date: 2026-12-03 10:00:00 +0900
categories: [블로그/기술문서]
tags: [incident, vmware, vcenter, zero-day, apt, 사고분석, knights-frontier]
---

최신 보안 사고 분석 첫 번째. 국가 연계로 추정되는 공격 조직이 VMware vCenter의 제로데이를 2개월 넘게 몰래 악용한 사건이다.

## 1. 사건 개요

- 대상 : VMware vCenter Server (가상화 환경을 중앙에서 관리하는 시스템)
- 취약점 : CVE-2026-123890 — vCenter 디렉터리 서비스(vmdir)의 인증 우회, CVSS 9.8
- 공격자 : 중국 연계로 추정되는 Armory Castle (구 UNC5221)
- 패치 공개보다 2개월 이상 앞서 제로데이로 악용됐다.

## 2. 근본 원인

vmdir의 인증 과정에서 세션 키가 예측 가능한 값(UUIDv1 타임스탬프)으로 만들어진 것이 원인이다.

- 공격자는 비밀번호 없이 이 세션 키를 복구할 수 있었다.
- 그 결과 최고 관리자 계정(administrator@vsphere.local)으로 인증된 세션을 얻었다.

인증의 핵심인 키가 추측 가능했다는, 인증 설계 자체의 결함이다.

## 3. 공격 흐름

제로데이 하나만 쓴 게 아니라 여러 단계를 엮었다.

1. 초기 침투 : 원격 지원 솔루션 BeyondTrust의 취약점(CVE-2026-102764)으로 들어와 웹셸을 설치하고 root 권한을 얻음.
2. 내부 이동 : EDR(탐지)이 없는 내부 리눅스 장비들을 거쳐 이동.
3. vCenter 장악 : vmdir를 악용해 내부 DB를 빼내고, SAML 서명 키를 탈취.
4. MFA 우회 : 탈취한 서명 키로 위조 인증 토큰(Golden SAML)을 만들어 다단계 인증을 무력화.
5. 데이터 탈취 : 암호화되지 않은 게스트 가상머신 디스크를 직접 읽어 도메인 컨트롤러의 계정 DB(NTDS)를 추출.

## 4. 타임라인

| 시점 | 사건 |
|---|---|
| 2026-08-29 | BeyondTrust 침해 (초기 침투) |
| 2026년 9월 초 | vCenter 제로데이 악용 시작 |
| 2026-11-19 | Broadcom 패치(VMSA-2026-0009) 공개 |
| 2026-11-20 | CISA가 KEV(실제 악용 목록)에 등재 |

## 5. 대응

- Mandiant가 취약점을 Broadcom에 비공개로 제보했고, 이후 GTIG·Mandiant가 공격 내용을 공개 분석했다.
- Broadcom이 전 지원 버전에 누적 패치를 배포했다. 단 vCenter 7.0은 공식 패치가 없어 격리·확장 지원이 필요하다.
- 침해가 의심되면 8월 말까지 거슬러 흔적을 점검하고, SAML 서명 인증서와 주요 키를 교체하라고 권고됐다.

## 6. 미흡했던 점 / 교훈

- 신뢰된 원격 지원 경로로 들어와서, 트래픽이 정상 관리자 활동처럼 보였다.
- 내부 장비와 vCenter에 EDR이 없어, 공격자가 로그가 거의 안 남는 곳으로만 움직였다.
- 서명 키가 털리자 MFA도 소용없었다.
- 게스트 디스크가 암호화돼 있지 않아, 디스크를 통째로 읽어도 게스트 OS에 로그가 안 남았다.
- vCenter 같은 관리 시스템은 최고 보안 등급(Tier 0)으로 취급하고, 중요 디스크는 암호화하며, 로그는 관리자가 손댈 수 없는 별도 저장소로 보내야 한다.

## 느낀점

패치 하나로 끝나는 문제가 아니라는 게 인상 깊었다. 공격자가 정상 경로로 들어와 로그가 안 남는 곳만 골라 움직이니, "뚫렸다는 사실조차 몰랐다"는 점이 무서웠다. 결국 탐지(로그·EDR)와 권한 분리가 패치만큼 중요하다는 걸 느꼈다.

## 용어 설명

- **vCenter** — VMware 가상화 환경을 중앙에서 관리하는 서버.
- **가상화 / 가상머신(VM)** — 한 물리 서버 위에 여러 대의 가상 컴퓨터를 돌리는 기술.
- **제로데이(zero-day)** — 패치가 나오기 전에 악용되는 취약점.
- **인증 우회** — 로그인 절차를 건너뛰고 접근 권한을 얻는 것.
- **APT** — 특정 대상을 오랜 기간 집요하게 노리는 조직적 공격(주로 국가 연계).
- **EDR** — 서버·PC 단말에서 공격 행위를 탐지·대응하는 보안 솔루션.
- **MFA(다단계 인증)** — 비밀번호 외에 추가 인증을 더 요구하는 방식.
- **SAML** — 로그인 정보를 안전하게 주고받는 표준(싱글사인온에 쓰임).
- **Golden SAML** — 서명 키를 훔쳐 위조한 인증 토큰으로 MFA까지 우회하는 공격.
- **NTDS** — 윈도우 도메인 컨트롤러가 가진 계정 정보 DB.
- **웹셸(web shell)** — 서버에 심어 두고 원격으로 조종하는 악성 스크립트.
- **KEV** — CISA가 관리하는 "실제 악용이 확인된 취약점" 목록.
- **Tier 0** — 장악되면 전체가 뚫리는 최고 등급 자산.

## 참고 자료

- [Cloud Security Alliance — Armory Castle vCenter 분석](https://labs.cloudsecurityalliance.org/research/csa-research-note-vcenter-cve-2026-123890-armory-castle-2026/)
- [Horizon3 — CVE-2026-123890 분석](https://horizon3.ai/attack-research/vulnerabilities/cve-2026-123890/)
- [SOC Prime — vCenter Zero-Day](https://socprime.com/blog/cve-2026-123890-critical-vmware-vcenter-zero-day-exploited-by-china-linked-hackers/)
- [The Hacker News — Critical VMware vCenter Flaw](https://thehackernews.com/2026/11/critical-vmware-vcenter-flaw-cvss-98.html)
- [Cyble — Patching vCenter Zero-Day](https://cyble.com/blog/cve-2026-123890-vcenter-zero-day-patching/)
