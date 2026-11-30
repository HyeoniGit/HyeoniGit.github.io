---
title: "OWASP Top 10 A03:2025 — 소프트웨어 공급망 실패"
date: 2026-11-30 09:00:00 +0900
categories: [블로그/기술문서]
tags: [owasp, supply-chain, 공급망, security, 리서치, knights-frontier]
---

OWASP Top 10 주제 중 A03 소프트웨어 공급망 실패에 대해서 조사해서 작성했습니당

## 0. 주제 선정 이유

최근 학교에서 오픈소스 프로그래밍 과목을 듣고 있는데, 남의 코드를 믿고 가져다 쓰는 것의 위험한 점에 대해 더 흥미가 갔다. 또, 최근 진행 하고 있는 X에서 매일 보안 이슈 스크랩하기 미션을 하던 중, 공급망 공격으로, CNN,BBC등 다양한 사이트에 악성 스크립트를 주입해 정보를 탈취 했던 기사가 기억나, 소프트웨어 공급망 실패를 주제로 선정하게 되었다.

## 1. 공급망이란?

요즘 프로그램은 처음부터 끝까지 내가 다 짜지 않는다. 남이 만든 라이브러리·오픈소스 패키지를 가져다 쓰고, 빌드 도구·CI/CD로 자동 조립하고, 패키지 저장소(npm, PyPI 등)를 통해 배포된다. 이 전체 과정이 소프트웨어 공급망이다.

## 2. 공급망 공격이란

공격자가 내 프로그램을 직접 뚫는 대신, 가져다 쓰는 과정 중 한 곳을 오염시키는 것이다. 그러면 그걸 쓰는 모든 사람이 한 번에 감염된다.

## 3. 공급망 공격 유형

| 유형 | 설명 |
|---|---|
| 오염된 의존성 | 내가 쓰는 라이브러리에 악성 코드가 심어짐 |
| 타이포스쿼팅(typosquatting) | `reqeusts`처럼 유명 패키지와 헷갈리는 이름으로 악성 패키지를 올려 오타 설치 유도 |
| 빌드/CI 변조 | 빌드 서버를 장악해 정상 코드에 악성 코드를 끼워 배포 |
| 업데이트 하이재킹 | 정상 업데이트 경로로 악성 업데이트를 내려보냄 |
| 유지보수자 탈취 | 패키지 관리자 계정을 뺏거나, 악의적 기여자가 신뢰를 얻은 뒤 백도어 주입 |

## 4. 실제 사례

- **SolarWinds (2020)** — 빌드 시스템이 뚫려 정상 업데이트에 백도어(SUNBURST)가 섞여 약 1.8만 고객에게 배포. 공급망 공격의 대표 사례.
- **Log4Shell / Log4j (2021, CVE-2021-44228)** — 전 세계가 쓰는 자바 로깅 라이브러리의 치명적 취약점. "낡고 취약한 의존성"이 얼마나 광범위한 피해를 주는지 보여줬다.
- **xz-utils 백도어 (2024, CVE-2024-3094)** — 악의적 유지보수자가 리눅스 압축 라이브러리에 백도어를 몰래 심어 sshd를 겨냥. 오픈소스 신뢰 모델의 허점을 드러냈다.
- **npm / PyPI 악성 패키지** — 타이포스쿼팅·계정 탈취로 올라온 악성 패키지가 꾸준히 발견된다.
- **Optimizely 하이재킹 (2026, OPTIMJACK)** — A/B테스트 스크립트가 오염돼 CNN·BBC 등 178개 사이트에 악성 스크립트가 주입됐다.

## 5. 왜 특히 위험한가

- **한 번 뚫으면 다 뚫림** — 수많은 다운스트림 사용자가 동시에 감염된다.
- **신뢰를 악용** — 믿고 쓰는 정상 경로로 들어와서, 사용자가 의심 없이 설치한다.
- **탐지가 어려움** — 서명된 정상 업데이트처럼 보인다.

## 6. 어떻게 막나 (방어)

- **SBOM (Software Bill of Materials)** — 내 프로그램이 쓰는 부품 목록표. 어떤 라이브러리·버전을 쓰는지 알아야 사고 때 빠르게 대응한다.
- **버전 고정(lockfile / pinning)** — 의존성 버전을 못 박아, 모르는 사이 악성 버전으로 바뀌는 걸 막는다.
- **SCA 도구** — Dependabot·Snyk 등으로 취약한 의존성을 자동 점검한다.
- **서명·검증** — Sigstore/cosign 등으로 패키지가 진짜인지 서명을 확인한다.
- **SLSA 프레임워크** — 빌드 파이프라인 무결성을 단계별로 보장하는 기준.
- **CI/CD 최소 권한** — 빌드 시스템 권한을 좁히고 보호해 변조를 막는다.
- **설치 전 확인** — 패키지 이름 오타(타이포스쿼팅) 주의, 유지보수자·다운로드 수 확인.

### 용어 설명 (방어 파트가 어렵다면)

위에 나온 낯선 단어들을 쉽게 풀면 다음과 같다.

- **의존성(dependency)** — 내 프로그램이 돌아가기 위해 가져다 쓰는 외부 코드(라이브러리·패키지).
- **라이브러리 / 패키지** — 남이 미리 만들어 둔 코드 묶음. 가져다 쓰면 직접 안 짜도 된다.
- **빌드(build)** — 내가 쓴 소스 코드를 실제 실행 가능한 프로그램으로 조립하는 과정.
- **CI/CD** — 코드를 자동으로 빌드·테스트·배포해 주는 자동화 과정. (Continuous Integration / Continuous Delivery)
- **SBOM (Software Bill of Materials)** — 내 프로그램이 쓰는 부품(라이브러리·버전) 목록표. 과자 성분표 같은 것.
- **lockfile / 버전 고정(pinning)** — 의존성의 정확한 버전을 파일에 못 박아 두는 것. (예: `package-lock.json`) 모르는 사이 다른 버전으로 바뀌는 걸 막는다.
- **SCA (Software Composition Analysis)** — 내가 쓰는 오픈소스에 알려진 취약점이 있는지 자동으로 검사해 주는 도구. Dependabot·Snyk가 그 예.
- **서명(signing) / Sigstore·cosign** — 패키지가 **진짜 제작자가 만든 것인지**를 디지털 서명으로 증명하고 확인하는 것·도구.
- **SLSA** — 빌드 과정이 중간에 변조되지 않았음을 **단계별 기준**으로 보장하는 프레임워크. (Supply-chain Levels for Software Artifacts)
- **타이포스쿼팅(typosquatting)** — 유명 패키지와 비슷한 **오타 이름**으로 악성 패키지를 올려, 사용자의 실수 설치를 노리는 수법.
- **다운스트림(downstream)** — 그 라이브러리를 가져다 쓰는 쪽(하위 사용자). 상류가 오염되면 하류가 다 같이 영향받는다.

## 한 줄 정리

> 공급망 실패 = 내가 믿고 가져다 쓰는 남의 코드·빌드·배포 경로가 오염되는 것. 한 곳만 뚫려도 그걸 쓰는 전부가 위험해진다.

## 느낀점

솔직히 지금까지, 패키지나 라이브러리를 설치하면서 내용물을 확인하고 설치 한 적이 없었다. 이번 주제를 공부하며 그렇게 믿고 쓰던 것이 공격 통로가 될 수 있다는 걸 알게 됐고, 앞으로는 출처나 버전이라도 한 번 더 확인해야겠다고 느꼈다.

## 참고 자료

- [OWASP Top 10:2025 공식](https://top10.owasp.org/2025/)
- [eSecurity Planet — OWASP Top 10 2025 분석](https://www.esecurityplanet.com/threats/news-owasp-top-10-2025/)
- [Cybersecurity News — OWASP Top 10 2025](https://cybersecuritynews.com/owasp-top-10-2025/)
- [The Register — New OWASP Top 10](https://www.theregister.com/2025/11/11/new_owasp_top_ten_broken/)
- [SecurityWeek — Two new categories](https://www.securityweek.com/two-new-web-application-risk-categories-added-to-owasp-top-10/)
- [ReversingLabs — 공급망 공격의 역사](https://reversinglabs.com/blog/a-partial-history-of-software-supply-chain-attacks)
- [Palo Alto — What is a supply chain attack](https://www.paloaltonetworks.com/cyberpedia/what-is-supply-chain-attack)
