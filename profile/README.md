<p align="center">
  <a href="https://46hz.co.kr">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/46HzLtd/46Hz/main/shared/brand/company-logo-on-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/46HzLtd/46Hz/main/shared/brand/company-logo.svg" />
      <img alt="46Hz Ltd." src="https://raw.githubusercontent.com/46HzLtd/46Hz/main/shared/brand/company-logo.svg" height="48" />
    </picture>
  </a>
</p>

<p align="center">
  <strong>So that even a quiet voice reaches someone · 조용한 목소리도 누군가에게 닿도록</strong><br />
  <a href="https://46hz.co.kr">46hz.co.kr</a> ·
  <a href="https://46hz.kr">46hz.kr</a> ·
  <a href="https://zetin.46hz.kr">zetin.46hz.kr</a> ·
  <a href="https://github.com/46HzLtd/46Hz">46HzLtd/46Hz</a>
</p>

---

## 46Hz Ltd.

**46Hz Ltd.** (유한회사 사십육헤르쯔) is a company in the Republic of Korea that builds open-source software and operates services for people’s well-being. Our name comes from the seventh Schumann resonance mode (~45.9 Hz) — just a name, with no audio or frequency feature.

- **[46Hz](https://github.com/46HzLtd/46Hz)** (`GNU AGPL-3.0-or-later`): Account-free anonymous slow-letter software built on Rust (`hz-server`, `hz-indexer`, `hz-seal`, offline-only `hz-unseal`), a Next.js web client, and native Android (`.NET MAUI`) & Windows (`WinUI 3`) apps.
- **[Zetin](https://zetin.46hz.kr)** ([about](https://46hz.kr/en/)): The public slow-letter service we run on 46Hz — free for everyone, with no ads, no paid features, and no selling of letters or derived data.

### Verifiable by design

- **No accounts**: Works with a device session and a `46HZ-XXXX-XXXX` migration code only — no names, email addresses, phone numbers, or passwords.
- **Receipt-time pure post-quantum sealing**: Original submitted text (`46hz-raw-v1`) and legally required connection records (`46hz-origin-v4`) are sealed on arrival using NIST Level 5 pure post-quantum cryptography (`ML-KEM-1024`, `ML-DSA-87`, `SLH-DSA-SHAKE-256s`). Nobody on the server can open them; decryption exists only in the offline-only `hz-unseal` tool.
- **Local PII masking & masked-only review**: Offline rules and an optional loopback Stage 1 local PII model mask personal details before storage, staff review, or optional external AI calls — neither staff nor external AI see unmasked user text.
- **Human-first safety & youth protection**: Moderators review letters and replies before delivery; letters from users who choose 14–17 go exclusively to trained counselors; offline crisis scanning and EXIT support resources always run without external AI.
- **Three-word personal staff sign-in**: No passwords, passkeys, or authenticator codes — staff sign in with three generated words stored only as keyed PBKDF2 digests.

---

## 유한회사 사십육헤르쯔

유한회사 사십육헤르쯔는 사람의 안녕을 위해 오픈소스 소프트웨어를 만들고 서비스를 운영하는 회사예요.

- **[46Hz](https://github.com/46HzLtd/46Hz)** (`GNU AGPL-3.0-or-later`): 가입·이름·연락처 없이 쓰는 익명 느린 편지함 소프트웨어예요. Rust 서버와 Next.js 웹, Android(`.NET MAUI`)·Windows(`WinUI 3`) 앱으로 이루어져 있어요.
- **[Zetin](https://zetin.46hz.kr)** ([소개](https://46hz.kr/ko/)): 46Hz로 누구에게나 무료로 운영하는 편지 서비스예요. 광고와 유료 기능이 없고, 편지와 데이터를 팔거나 AI 학습에 쓰지 않아요.

### 코드로 확인할 수 있는 약속

- 편지·답장·구절 댓글의 원문(`46hz-raw-v1`)과 법령이 요구하는 접속 기록(`46hz-origin-v4`)은 접수 즉시 대표의 오프라인 순수 양자 내성(NIST Level 5) 열쇠로 봉인되어 서버와 운영진이 열 수 없어요.
- 오프라인 규칙과 선택적 1단계 로컬 PII 모델로 개인정보를 가린 글만 저장하고 운영진·상담가·외부 AI가 살펴요.
- 모든 편지와 답장은 운영진이 검토해 승인한 뒤 전해지며, 14~17세의 편지에는 상담가만 답장해요. 오프라인 위기 검사와 EXIT 지원 안내는 외부 AI 없이도 항상 동작해요.
- 운영진은 비밀번호나 패스키 없이 세 개의 생성 단어로 로그인해요.

---

## 简体中文

**46Hz Ltd.（유한회사 사십육헤르쯔）** 开发开源匿名慢信箱软件 **[46Hz](https://github.com/46HzLtd/46Hz)**（[`README.zh-CN.md`](https://github.com/46HzLtd/46Hz/blob/main/README.zh-CN.md)，GNU AGPL-3.0-or-later），并向所有人免费运营信件服务 **[Zetin](https://zetin.46hz.kr)**（[产品介绍](https://46hz.kr/zh/) · [公司主页](https://46hz.co.kr/zh/)）。信件原文与法律要求的连接记录在收到时即以纯抗量子密钥封存，服务器与工作人员均无法打开；个人信息在本地遮蔽后才交由审核与可选外部 AI 处理。

---

## Links

| | Link |
| :--- | :--- |
| Company | [46hz.co.kr](https://46hz.co.kr) ([한국어](https://46hz.co.kr/ko/) · [English](https://46hz.co.kr/en/) · [中文](https://46hz.co.kr/zh/)) |
| Product guide | [46hz.kr](https://46hz.kr) ([한국어](https://46hz.kr/ko/) · [English](https://46hz.kr/en/) · [中文](https://46hz.kr/zh/)) |
| Live service | [zetin.46hz.kr](https://zetin.46hz.kr) |
| Source code | [github.com/46HzLtd/46Hz](https://github.com/46HzLtd/46Hz) ([한국어 README](https://github.com/46HzLtd/46Hz/blob/main/README.md) · [简体中文 README](https://github.com/46HzLtd/46Hz/blob/main/README.zh-CN.md)) |
| Community & legal | [Contributing](https://github.com/46HzLtd/46Hz/blob/main/CONTRIBUTING.md) · [Security](https://github.com/46HzLtd/46Hz/blob/main/SECURITY.md) · [Trademark](https://github.com/46HzLtd/46Hz/blob/main/TRADEMARK.md) |
| Contact | `official@46hz.co.kr` |

> [!NOTE]
> 46Hz and Zetin are not medical services, diagnostic tools, or real-time crisis counseling. Public GitHub issues are for technical topics only — please do not share personal stories there. If you need urgent support right now, please visit [zetin.46hz.kr/support-resources](https://zetin.46hz.kr/support-resources) (Republic of Korea: **109**, 24/7 · Mainland China: **400-161-9995**).
