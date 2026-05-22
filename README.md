# 그로우업해커스 (GrowUpHackers)

> **0 에서 hacker 까지 — 블록 단계별 누적 학습 path**
> *From absolute zero to hacker — one block at a time.*

PC 가 무엇인지, OS 가 무엇인지, 터미널이 무엇인지조차 모르는 사람도 따라갈 수 있도록 만든 한국어 first 해킹 / 보안 입문 라인입니다. 외부 가입 / 외부 sandbox 의존 X — 콘텐츠 + 실습 + 시각화 누적 블록 = 모두 자체 구축.

운영자 ([@wildeconforce](https://github.com/wildeconforce)) 본인 도 동기 학습. 유입 사용자 + 운영자 + Claude 가 같이 자라는 라인.

---

## 무엇을 만들 것인가

- **타겟**: PC / 코딩 / 영어 / IT 0 입문자 (한국 first, 글로벌 추후)
- **포맷**: 5-15 분짜리 작은 블록 누적. 한 블록 끝 = 다음 블록 unlock.
- **페이스**: 하루 1 블록 또는 2-3 일 1 블록 (= 무리없는 라인)
- **호스트**: [wildeconforce.com/growuphackers/](https://wildeconforce.com/growuphackers/) (= 라이브 예정)
- **콘텐츠 라이센스**: CC BY 4.0 (= 자유 인용 가능, 출처 표기 필요)

## 학습 path (= 20-30 블록 sketch)

### Phase 1 — PC 와 친해지기 (Block 1-5)

| # | 블록 | 형식 | 시간 |
|---|------|------|------|
| 1 | PC + OS = 무엇 | 개념 | 5-10 분 |
| 2 | 터미널 + 첫 명령어 5 종 | 실전 | 10 분 |
| 3 | 파일 + 폴더 + 권한 | 개념 | 8 분 |
| 4 | 프로그램 + Python 첫 `print` | 실전 | 10 분 |
| 5 | 네트워크 + ping / curl | 개념 + 실전 | 12 분 |

### Phase 2 — 보안 기본 (Block 6-10)

| # | 블록 |
|---|------|
| 6 | 비밀번호 + 해시 = 무엇 |
| 7 | 암호화 = 평문 vs 암호문 |
| 8 | SSH + 원격 접속 |
| 9 | Hack 윤리 + 합법 vs 불법 line |
| 10 | 첫 CTF mini = 단순 base64 박힌 파일 |

### Phase 3 — 본격 CTF 입문 (Block 11-20)

Reverse engineering / Web 보안 (SQL injection / XSS) / Cryptography (시저 암호) / Forensic (메타데이터) / OSINT (공개 정보).

각 블록 = 매우 단순 + 입문 라인.

---

## 핵심 차별화

| 라인 | 그로우업해커스 | TryHackMe / HackTheBox / PicoCTF |
|------|----------------|----------------------------------|
| 입문 난이도 | **진짜 0** (= PC 처음 만지는 사람) | 입문 단계도 이미 어려움 |
| 언어 | 한국어 first | 영어 first |
| 가입 | 불필요 (Phase 1 까지) | 필수 |
| 콘텐츠 | 5-15 분 짜리 단순 블록 | 30 분 ~ 1 시간 |
| sandbox | 자체 (Pyodide 등 browser 안) | 별도 VM / 가입 필요 |
| 비용 | 무료 (Phase 1) | 일부 유료 |

---

## 진행 현황

| 단계 | 상태 | 완료일 |
|------|------|--------|
| 컨셉 + brand 결정 | 완료 | 2026-05-22 |
| GitHub repo + README | 완료 | 2026-05-22 |
| Block 1 본문 작성 | 진행 | (예정) 2026-05-22 |
| `pages/growuphackers/` 라우팅 | 대기 | 2026-05-22 |
| Block 1 라이브 | 대기 | 2026-05-22 |
| Block 5 까지 라이브 | 대기 | 2026-05-30 |
| Phase 2 (Block 6-10) 라이브 | 대기 | 6 월 |
| Phase 3 (Block 11-20) 라이브 | 대기 | 7 월 |

---

## 기술 stack

- **UI** = Next.js 14 + Tailwind (= `wildeconforce.com` 본 site 의 sub-path)
- **콘텐츠** = markdown 본문 + SVG / Lottie 블록 시각화
- **실전 코드 실행** = client-side Pyodide (= browser 안 Python) 또는 = 단순 JS sandbox
- **사용자 진척 state** = Supabase 무료 티어 (= Phase 2 부터)
- **인프라 비용** = 거의 0 (= Vercel + Supabase 무료 티어)

---

## 참여 (= 일단 watch / star / issue)

- **GitHub** = 본 repo
- **사이트** = [wildeconforce.com/growuphackers/](https://wildeconforce.com/growuphackers/) (= 라이브 예정)
- **dev.to** = [@wildeconforce](https://dev.to/wildeconforce)
- **LinkedIn** = [@wildeconforce](https://www.linkedin.com/in/wildeconforce)

각 블록 = wildeconforce.com 일지로 publish 후 = 본 repo 의 `content/` 에 markdown 박힘. issue / PR / 댓글 환영.

---

## 메타 운영 방식

- **운영자 (Jack An, [@wildeconforce](https://github.com/wildeconforce))** = 학습 + 유입 사용자 응대 + brand / pace 결정 + 외부 announce
- **Claude (= AI 도우미)** = 블록 콘텐츠 작성 + UI 컴포넌트 + 라우팅 + 시각화 + 진척 state

운영자 본인 도 학습자 입니다. 블록 본문 = "내가 어제 처음 만진 것" 의 일지 형식 + 입문자 입장. 즉 = 가르치는 라인이 아니라 = **같이 자라는 라인**.

---

## 라이센스

- 콘텐츠 (= 블록 본문) = CC BY 4.0
- 코드 (= 라우팅 / UI 컴포넌트 / sandbox) = MIT

---

## 영문 요약 (English summary)

**GrowUpHackers** is a Korean-first beginner hacking/security learning path designed for absolute zero — for people who do not know what a PC is, what an OS is, or what a terminal is. No external API integration. No external sandbox dependency for early blocks. Just a sequence of 5-15-minute self-contained blocks that build on each other.

The site lives at `wildeconforce.com/growuphackers/`. The operator ([@wildeconforce](https://github.com/wildeconforce)) is also a learner. Incoming users, operator, and Claude (the AI assistant) all grow together.

Pace: 1 block per day or 1 block per 2-3 days. No rush. Phase 1 (Blocks 1-5) covers PC basics + terminal + Python `print`. Phase 2 (6-10) covers security fundamentals. Phase 3 (11-20) covers CTF basics.

License: content CC BY 4.0, code MIT.
