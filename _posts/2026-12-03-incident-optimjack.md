---
title: "보안 사고 분석 ② Optimizely 공급망 하이재킹 (OPTIMJACK)"
date: 2026-12-03 10:30:00 +0900
categories: [블로그/기술문서]
tags: [incident, supply-chain, optimizely, optimjack, skimming, 사고분석, knights-frontier]
---

최신 보안 사고 분석 두 번째. 여러 유명 사이트가 쓰던 A/B 테스트 도구 하나가 오염되자, 그걸 쓰던 178개 조직이 한꺼번에 당한 공급망 공격이다.

## 1. 사건 개요

- 대상 : Optimizely Web Experimentation (웹사이트 A/B 테스트 도구)
- 이름 : OPTIMJACK
- 규모 : 오염된 스니펫 188개, 178개 조직 (금융·기술·유통·미디어·여행·의료)
- 발생 : 2026년 11월 16일
- 성격 : 신뢰하던 서드파티 스크립트가 오염된 공급망 공격 (OWASP 2025 A03에 해당)

## 2. 근본 원인

공격자가 고객이 관리하는 Project JavaScript 영역에 악성 로더를 넣었고, 이것이 Optimizely 정식 CDN(cdn.optimizely.com)을 통해 방문자 브라우저에서 실행됐다.

- CDN 캐시 포이즈닝이 아니다. 악성 코드는 유효한 인증서를 단 신뢰된 Optimizely 인프라에서 정상적으로 배포됐다.
- Optimizely는 "Experimentation 취약점이 악용됐다"고만 밝혔고, CVE·기술적 근본 원인·영향 버전·전체 피해 목록은 공개하지 않았다. (이 부분은 아직 불명확하다.)

## 3. 악성 코드가 한 일

브라우저에서 실행되며 여러 공격을 동시에 했다.

- 암호화폐 지갑 치환 : 복사한 지갑 주소를 공격자 주소로 바꿔치기 (직접 탈취액 약 $7,040).
- 카드 스키밍 : 입력 폼을 감시해 카드번호·만료일·CVV를 탈취 (Stripe·Adyen 같은 외부 결제창은 접근 불가).
- 정보 수집 : 쿠키, 화면 캡처를 공격자 서버로 전송.
- iOS 익스플로잇 : 아이폰·아이패드 방문자에겐 iOS 버전을 식별해 익스플로잇 체인을 숨겨진 iframe으로 로드.

## 4. 대응

- Optimizely : 취약점 수정, 주입된 코드 제거, 계정 보안 조치, 배포 보호 장치 추가.
- 고객 권장 : 운영 중인 스니펫을 원본과 대조 검증, Optimizely 계정·API 자격증명 점검 및 교체, 민감 페이지(결제·로그인)는 검증 전까지 스니펫 일시 중지.

## 5. 미흡했던 점 / 교훈

- "신뢰된 출처니까 괜찮다"는 가정이 무너졌다. 도메인 허용목록이나 CDN 신뢰로는 막지 못했다.
- CSP가 있어도, 호스트 페이지 안에서 실행되는 inline 로더는 못 막을 수 있다.
- CVE도, 정확한 피해 규모도 공개되지 않아 대응이 어려웠다.
- 내가 직접 안 짰더라도 클라이언트에서 돌아가는 서드파티 코드는 한 번 믿고 끝이 아니라, 계속 무결성을 감시(SRI, 변경 탐지)해야 한다.

## 느낀점

내가 OWASP A03(공급망)에서 공부한 내용이 실제로 어떻게 터지는지를 그대로 보여준 사례였다. "유명하고 믿을 만한 도구니까 안전하다"가 오히려 공격 통로가 됐다는 점이 와닿았다. 서드파티 하나를 붙일 때도 그게 뚫리면 어떻게 되는지 생각해야겠다.

## 용어 설명

- **공급망 공격** — 내가 믿고 쓰는 외부 코드·서비스를 오염시켜, 그 사용자를 한 번에 노리는 공격.
- **서드파티(third-party)** — 내가 아니라 외부 업체가 만든 코드·서비스.
- **CDN** — 콘텐츠를 전 세계에 빠르게 배포하는 서버망.
- **스니펫(snippet)** — 사이트에 심는 짧은 코드 조각.
- **로더(loader)** — 다른(악성) 코드를 불러오는 작은 코드.
- **스키밍(skimming)** — 결제·카드 정보를 몰래 빼내는 것.
- **iframe** — 한 페이지 안에 다른 페이지를 끼워 넣는 요소.
- **CVE** — 공개적으로 등록된 취약점 고유 번호.
- **CSP** — 페이지가 어떤 스크립트를 실행할 수 있는지 제한하는 브라우저 보안 정책.
- **SRI** — 불러오는 스크립트가 변조됐는지 해시로 검증하는 기능.

## 참고 자료

- [Deepwatch — CA-26-048 OPTIMJACK 분석](https://www.deepwatch.com/labs/ca-26-048-optimjack-optimizely-web-experimentation-supply-chain-attack/)
- [Unit 42 (Palo Alto) — OPTIMJACK 교훈](https://unit42.paloaltonetworks.com/optimjack-supply-chain-attack/)
- [Bitsight — Optimizely 공급망 공격](https://www.bitsight.com/blog/cve-2026-132224-optimizely-third-party-supply-chain-attack)
- [Gurucul — OPTIMJACK, 178개 조직 피해](https://gurucul.com/blog/optimjack-how-attackers-abused-optimizely-to-deliver-malicious-javascript-to-178-organizations/)
- [The Hacker News — Hijacked Optimizely Scripts](https://thehackernews.com/2026/11/hijacked-optimizely-scripts-served-card.html)
