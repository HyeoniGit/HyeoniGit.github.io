---
title: "보안 이슈 스크랩"
date: 2026-11-16 09:00:00 +0900
categories: [블로그/기술문서]
tags: [security-news, scrap, knights-frontier]
pin: true
---

매일 X(트위터)에 올라오는 최신 보안 이슈를 모아 두는 기록.
Knights Frontier 3기 활동 기간 동안 꾸준히 채운다. 각 항목은 링크 + 한 줄 요약.

> 월별로 나눠서 쌓는다. 아래로 갈수록 최신.
{: .prompt-info }

## 2026-11

| 날짜 | 주제 | 요약 | 링크 |
|:---:|---|---|:---:|
| 11.16 | 메타 벌금 (이탈리아) | 페이스북이 안드로이드 사용자 사진 갤러리에 명시적 동의 없이 접근(기본 활성화, 약 2천만 명 영향)한 혐의로 이탈리아가 8억 500만 유로 벌금 부과, 60일 내 시정 명령 | [🔗](https://x.com/TheHackersNews/status/2121928494527685015?a=-nNhxU1_Ccll5WOOnVo&s=32) |
| 11.17 | Optimizely 스크립트 하이재킹 (OPTIMJACK) | A/B테스트 도구 Optimizely 취약점을 악용해 CNN·BBC·Zoom 등 178개 조직 사이트에 악성 스크립트 주입 — 카드 정보·암호화폐 지갑 주소 탈취, iOS 익스플로잇 킷 로드 (공급망 공격) | [🔗](https://thehackernews.com/2026/11/hijacked-optimizely-scripts-served-card.html) |
| 11.19 | PHP 보안 업데이트 (치명적 취약점) | PHP 보안팀이 모든 지원 브랜치의 취약점을 수정하는 업데이트를 11/19 배포 예정, 최고 등급 critical. 세션 업로드 진행률 기능의 RCE(CVE-2026-115560) 포함이나 비기본 설정에서만 악용됨. 버전 점검·패치 촉구 | [🔗](https://cybersecuritynews.com/php-critical-vulnerabilities/) |
| 11.20 | phpAfterShell (PHP RCE 상세) | PHP 세션 파일 조작을 원격 코드 실행으로 바꾸는 취약점(CVSS 9.2) 상세 공개. 10월 PHP2Shell 패치가 근본 원인을 못 고쳐 재등장, 기본 파일 기반 세션 핸들러에 영향. 8.2.36/8.3.37/8.4.28/8.5.13/8.6.0으로 업데이트 필요, 실제 악용 사례는 아직 없음 | [🔗](https://x.com/TheHackersNews/status/2123463167741456864) |
| 11.21 | Meta Muse AI 에이전트 장악 (연구 시연) | 악성 웹페이지 한 번으로 Meta의 AI 에이전트 Muse를 공격 — 프롬프트 인젝션으로 대화·메모리 탈취·변조 후, 내장 브라우저+리눅스 커널 결함을 엮어 클라우드 머신 전체 장악. 실사용자 공격 아닌 연구실 시연, 공개 전 패치됨. AI 에이전트가 외부 웹을 읽고 행동할 때의 위험 사례 | [🔗](https://thehackernews.com/2026/11/a-single-malicious-webpage-let.html) |
| 11.22 | KEPCO(한국전력) 대규모 개인정보 유출 | 해커가 KEPCO의 두 시스템에 무단 접근해 고객 서비스 이용자 650,487명 + 조달 시스템 이용자 869,761명(총 약 152만 명) 정보 유출. 이름·주민등록번호·은행 계좌·신용카드·전기요금 청구 기록·직원 연락처 포함. 11/20 발견 후 외부 접근 차단, 국정원 등과 조사 중. 지난 한 달 새 두 번째 사고(이전엔 직원·파트너 35,528명 영향) | [🔗](https://x.com/DarkWebInformer) |
| 11.23 | N-able Mail Assure 치명적 취약점 (CVE-2026-134624) | MSP용 메일 필터링 서비스 Mail Assure/SpamExperts의 SSRF 취약점(CVSS 9.3). 침해 사고 조사 중 발견 — 고권한 API 사용자가 서버로 하여금 내부 호스트·포트에 접속하게 만들 수 있음(코드 실행은 아님). LDAP 동기화의 연결 확인 기능에 목적지 제한이 없던 게 원인. 빌드 20261121.1943에서 패치(호스티드는 자동 적용), 실제 악용은 침해된 서버 1대 외 정황 없음 | [🔗](https://thehackernews.com/2026/11/n-able-discloses-critical-mail-assure.html) |
| 11.24 | VMware vCenter 인증 우회 (CVE-2026-123890) | vCenter의 Directory Service에 인증 우회 취약점(CVSS 9.8). 네트워크 접근만으로 인증을 우회해 시스템 장악 가능. 패치보다 2개월 이상 앞서 **제로데이로 악용**됨 — 중국 연계 첩보 조직(Armory Castle)이 9월 초 이미 침투한 망 안에서 vCenter 관리자 권한 획득(Mandiant 보고). Broadcom이 전 지원 브랜치 패치, 우회책 없음 | [🔗](https://thehackernews.com/2026/11/critical-vmware-vcenter-flaw-cvss-98.html) |
| 11.25 | Drupal 설치 과정 RCE (CVE-2026-132165) | Drupal 코어 설치 기능 결함(CVSS 9.8). 비인증 공격자가 설치 과정("안전하게 실패하지 못함")을 악용해 사이트 장악·코드 실행 가능. 패치 공개됐으나 공개 직후 **실제 악용 확인**돼 CISA KEV 등록 | [🔗](https://thehackernews.com/2026/11/drupal-patches-critical-installer-flaw.html) |
| 11.26 | Hex.pm 레지스트리 RCE (CVE-2026-129514, CVSS 10.0) | Elixir/Erlang 패키지 레지스트리 Hex.pm **서버 코드**의 역직렬화 RCE(2016년부터 존재). 공격자가 서비스 계정 권한으로 OS 명령 실행 → 운영 서버 6대에 익스플로잇 흔적, **실제 악용 확정**(UTC 18:16~18:29 익스플로잇 요청 69건). 약 15분 만에 패치, 전 사용자 강제 로그아웃·토큰 교체. 단 **패키지 변조 흔적은 없음**, 데이터(이메일·비번 해시·2FA 시크릿·비공개 패키지) 유출 여부는 배제 못 함(확인 필요) | [🔗](https://thehackernews.com/2026/11/hackers-exploited-cvss-100-hexpm-rce.html) |
| 11.27 | 스위스, AI 기반 공격의 핵심 인프라 침해 확인 | 스위스 NCSC가 AI 에이전트를 활용한 사이버공격 5건을 확인, 그중 4건에서 실제 침해 발생. 핵심 인프라 운영사 3곳을 겨냥해 2곳이 뚫렸으나 큰 서비스 중단 보고는 없음. 기술적 세부는 공개되지 않았고, 이전 공식 발표와 공격 건수가 달라진 점은 설명 없음(확인 필요). AI 에이전트가 공격에 실전 투입된 사례로 주목 | [🔗](https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html) |
| 11.28 | 1Password 침해 (GitHub 계정 경유) | 직원 **GitHub 계정** 탈취로 시작 — 공격자가 소스 코드에 접근하고 백엔드 서비스에 악성 코드 푸시, 일부 고객 **계정 메타데이터**(이름·이메일·계정ID·공개키·SRP 파라미터·초대/복구 토큰)와 비공개 레포 소스 코드 유출. 과장된 "1Password Hacked" 제목과 달리 **볼트 내용(비밀번호·시크릿·복구키)은 유출 안 됨**(1Password 주장) — 볼트는 사용자만 가진 키로 암호화, 유출된 토큰도 SSO나 이메일 코드 없이는 단독 사용 불가. 영향 계정은 소수·개별 통지. 대응: GitHub 계정 차단·토큰 폐기·자격증명 교체, 초대/복구 코드 6자리→10자로 연장 | [🔗](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html) |
| 11.29 | Cacti 제로데이 RCE (미패치) | 모니터링 툴 Cacti Core 1.2.31의 게스트 계정을 통한 원격 코드 실행(RCE) 제로데이. 공개된 PoC(4HTTP2SHELL/4HTTP2ROOT)는 비숫자 값이 설정에 검증 없이 저장되는 결함을 악용해 Cacti 서버 사용자 권한으로 코드를 실행함. 단 게스트 계정은 0.8.7부터 **기본 비활성**이라 수동으로 켜둔 곳만 영향. CVE 아직 미발급, 실제 악용 정황은 보도에 언급 없음(확인 필요). 게스트 계정 비활성화 권고 | [🔗](https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html) |
| 11.30 | Drupal 설치 과정 2차 결함 (CVE-2026-136716) | 11.25 올린 설치 RCE(CVE-2026-132165, SA-CORE-2026-017) 패치가 **남긴 틈**을 노린 후속 결함. 이번 건은 RCE가 아니라 **접근 우회(access bypass) → 사이트 장악** — 유형이 다름. 설치가 미완료·비정상 상태라 설치 스크립트가 외부에서 접근 가능한 사이트가 대상. Drupal 보안팀이 **실제 악용 확인**(SA-CORE-2026-019), CISA KEV 등록. 수정: 11.4.14 / 11.3.23 / 10.6.23 + 업데이트 훅 실행 필요. (KEV 등재일 등 일부 세부는 애그리게이터 출처라 확인 필요) | [🔗](https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/) |

## 2026-12

| 날짜 | 주제 | 요약 | 링크 |
|:---:|---|---|:---:|
| 12.02 | Rejetto HFS 쿠키 위조 → RCE 체인 (CVE-2026-61500, CVSS 9.3) | Rejetto HFS(HTTP File Server) 취약점. "RCE" 통칭은 과장 — 단일 메모리 손상 버그가 아니라 **체인**임. 약한 난수 생성기 탓에 로그인 응답의 예측 가능한 값에서 세션 쿠키 서명키를 복구 → 관리자 쿠키 위조 → `server_code` 설정 기능으로 코드 실행. 단 비인증 상태로 체인이 완성돼 위험도는 높음. 7월에 이미 패치됐고 11/30 CISA KEV 등록. GreyNoise가 AI 기반 공격툴을 쓴 GT13 캠페인 보고 — 침해한 HFS 서버를 Check Point 관리 서버 공격 **릴레이**로 활용(피해 규모 수치는 없음, 확인 필요). 같은 CISA 고지에 묶인 TYPO3 결함(CVE-2026-125160, CVSS 6.3)은 RCE 아니라 **정보 노출**(업로드 경로·URL 노출 → 특정 설정서 XSS)이고, 실제 악용은 TYPO3 advisory 주장뿐(확인 필요) | [🔗](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |
| 12.03 | "Django4Shell" — 이름값보다 조건 까다로움 (CVE-2026-124827) | Django의 GeoDjango(RasterField)에서 **임의 파일 쓰기 → 원격 코드 실행(RCE) 가능** 결함(CVSS 9.0). 다만 "4Shell/RCE" 네이밍과 달리 **비인증 RCE는 아님** — 발견자 본인이 "주요 요건은 staff(관리자급) 인증"이라 명시했고, Django 공식 권고도 "드라이버에 따라 RCE **가능성**"이라는 조건부 표현. 전제조건: GeoDjango + RasterField 모델이 ModelForm/admin으로 노출 + 특정 GDAL 드라이버(EHdr). 8월(CVE-2026-15307)·10월(CVE-2026-87890) 패치가 불완전해 재발한 **3번째 케이스**. 실제 악용은 보도에 언급 없음(미발생이 아니라 '확인 필요'). 수정: Django 6.1.4 / 6.0.11 / 5.2.20 (12/2, 취약점 7개 묶음으로 배포) | [🔗](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html) |
| 12.03 | RabbitMQ OAuth2 인증 우회 (GHSA-cfvg-5q96-8mhm, CVSS 9.1) | RabbitMQ 관리 플러그인의 OAuth2 프록시 결함. "자격증명 없이 관리자 접근" 제목은 과장 — 실제로는 **인증 우회(토큰 민팅)**이고 RCE 아님. 인증하지 않은 호출자에게도 프록시가 브로커의 client secret을 붙여 서명 토큰을 발급, 관리자 권한은 **IdP가 admin 스코프를 내줄 때만** 성립하는 조건부. 연구자 PoC로 4.4.0 이미지에서 무자격 토큰 발급·영구 관리자 계정 생성 확인, 단 **실제 악용 사례는 보고 없음**. 취약 프록시는 4.3.3(2026-07)부터 유입, **4.4.1/4.3.8에서 패치**(2026-11-16). 4.2 브랜치는 커뮤니티 패치 없음(상용 지원만). 완화책: `management.oauth_client_secret` 제거 또는 관리 포트 앞단에 인증 배치. CVE는 할당 대기(확인 필요) | [🔗](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html) |
| 12.04 | CODESYS 산업용 컨트롤러 비인증 RCE (CVE-2026-127148, CVSS 9.8) | 산업용 PLC 런타임 CODESYS의 온라인 서비스 처리부 **경계 밖 쓰기(OOB write)** 결함. **패스워드·사용자 조작 없이** 네트워크 접근만으로 원격 코드 실행. CODESYS 런타임을 탑재한 약 26개 제품 영향(Beckhoff CX·WAGO·PLCnext·라즈베리파이 등). "1천만 대"는 벤더의 **전체 생태계 규모**지 취약 기기 수가 아님(확인 필요), 인증된 SIL 안전기능 무력화 여부는 **"시연 안 됨"**. Group1은 3.5.22.50 패치 배포됐으나 리눅스/WAGO/라즈베리파이 등 **Group2는 패치(4.24.0.0)가 12월 예정으로 아직 없음** — 대부분 벤더 펌웨어에 포함돼 기기 제조사 업데이트가 나와야 적용됨. 실제 악용 정황 없음(Limes Security 연구실 시연 PLC2SHELL, 7월 벤더 신고, CERT@VDE VDE-2026-169). | [🔗](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) |
| 12.04 | Acronis 백업 플러그인 제로데이 (CVE-2026-87887) | Acronis Backup의 **cPanel/WHM 플러그인 및 Plesk 확장** 제로데이. "백업 플러그인 해킹" 류 제목과 달리 RCE 아니라 **잘못된 권한 검사(CWE-863) → 민감정보 노출**임. 권한 검사 허점을 악용해 cPanel 서버의 민감 데이터를 탈취 — 실제 악용 확인돼 **CISA KEV 등재**, Acronis 긴급 패치 배포. 올해 **두 번째** Acronis 백업 플러그인 제로데이. 등급은 대체로 'high'로 보도되나 정확한 CVSS·유출 데이터 범위는 출처마다 달라 확인 필요. 대응: 플러그인/확장 즉시 업데이트 | [🔗](https://www.helpnetsecurity.com/2026/12/04/acronis-backup-plugin-vulnerability-exploited-cve-2026-87887/) |
