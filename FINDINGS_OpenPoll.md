# FINDINGS — OpenPoll 재분석 (2026.09.06)

> 조사 대상: 로컬 클론 `/home/tmakdrl/project/OpenPoll` (origin = `lovejg/Openpoll`)
> 지시서: `TASKS_재분석_OpenPoll.md` · 1차 분석: `면접준비_02_OpenPoll.md`
> 저장소 코드 수정 **0건** (조사 전용). 모든 수치에 실행 명령과 출력을 병기함.

## 구간 정의

| 구간 | 기간 | 성격 |
|---|---|---|
| **pre-A** | 2026-01-24 ~ 01-27 | 본인 합류 전 (프론트 초기 구성) |
| **A** | 2026-01-28 ~ 03-06 | 본인 참여 구간. **서류가 주장하는 기간** |
| **B** | 2026-03-07 ~ 05-15 | 본인 하차 후 팀 작업 |
| **C** | 2026-07-06 (`9279136`) | 서비스 종료 후 본인 단독 정비 |
| **post-C¹** | 2026-07-20 | 조보근(Aen) 문서 작업 4건 |
| **post-C²** | 2026-08-05 | 본인 README 재작성 4건 |

> post-C¹·post-C²는 지시서의 A·B·C 어디에도 속하지 않아 별도 라벨을 부여함.

실행 환경 메모: `git`이 Windows PATH에 없어 **모든 git 명령은 `wsl.exe -d Ubuntu-22.04` 경유**로 실행함.

---

## 1. 저장소 기본 정보

### 1-1. 주소 3개의 상태

```bash
curl -sS https://api.github.com/repos/<owner>/<repo> | grep -E '"(full_name|private|fork|created_at|pushed_at)"'
```

| 출처 | 주소 | 공개 여부 | fork | 생성 | 최종 push |
|---|---|---|---|---|---|
| 면접준비_02 (개인 사본) | `github.com/lovejg/OpenPoll` | **공개** (`private: false`) | `false` | 2026-08-05 | 2026-08-06 |
| 면접준비_02 (원본) | `github.com/P2P-J/OpenPoll` | **공개** (`private: false`) | `false` | 2026-01-24 | 2026-09-01 |
| 당근 이력서 | `github.com/prgrms-web-devcourse-final-project/WEB3_4_OpenPoll_BE` | 🔴 **공개 아님 (HTTP 404)** | — | — | — |

- 3번 주소는 웹·API 모두 **404**. 미인증 404이므로 *private*인지 *미존재*인지 **구분 불가**(`gh` 미설치). → **`확인 불가`: private 여부.** 확정된 것은 "미인증 사용자에게 열리지 않는다"까지.
  - *(지시에 따라 이 사실은 본 항목에만 기록하고 2장 판정에는 반영하지 않음. 이력서는 개인 사본 주소로 수정 완료됨.)*
- `lovejg/OpenPoll`은 **GitHub fork가 아님**(`"fork": false`, 생성일 2026-08-05). 이력을 통째로 push한 **독립 사본**.
- 웹페이지 요약이 "forked from P2P-J"라고 보고했으나 API 값과 상충 → **API 값 채택.**

### 1-2. 이력 일치 / 분기점

각 커밋의 존재를 API로 조회(`/repos/{r}/commits/{sha}`, 200=존재, 422=없음):

| 커밋 | 날짜 | lovejg | P2P-J |
|---|---|---|---|
| `1500685` 초기 백엔드 | 01-28 | 200 | 200 |
| `a631aba` A 끝 | 03-06 | 200 | 200 |
| `9279136` C | 07-06 | 200 | 200 |
| `f439005` | 08-05 | 200 | **200** ← 공통 마지막 |
| `f5bba76` | 08-05 | 200 | **422** ← 분기 시작 |
| `14f187b` 로컬 HEAD | 08-05 | 200 | 422 |

- **C 구간까지는 원본·사본이 동일 이력.** 분기점은 `f439005` 직후(2026-08-05).
- 이후 lovejg는 `39bb0c6`(08-06)까지, **P2P-J는 `87f7f4b`(2026-09-01)까지** 각자 진행.
- **로컬 클론은 두 원격보다 뒤처져 있음** (`git rev-parse HEAD origin/main` → 둘 다 `14f187b`, 원격 추적 ref가 낡음).

### 1-3. 커밋 수 · 구간 경계

```bash
git log --oneline | wc -l                        → 344   (merge 포함)
git log --oneline --no-merges | wc -l            → 236   (merge 제외)
git log --no-merges --oneline --author=tmakdrl@naver.com --author=lovejg | wc -l → 40
```

본인 identity 3개(`tmakdrl <tmakdrl@naver.com>` 36 + `박찬영 Park Chan Young <…lovejg@users.noreply>` 3 + `lovejg <tmakdrl@naver.com>` 1) 합계 **40**.

구간별 no-merge 커밋 수 (author date를 KST로 정규화해 버킷팅):
```bash
git log --no-merges --format='%ad' --date=format-local:'%Y-%m-%d' | sort | awk '...'
→ pre-A=6  A=143  B=78  C=1  post-C=8  TOTAL=236
```

| 구간 | 경계 | 해시 | 일시(KST) | 작성자 | 메시지 |
|---|---|---|---|---|---|
| pre-A | 첫 커밋 | `f917834` | 2026-01-24 16:28:06 | Aen | Initial commit |
| **A** | 시작 | `1500685` | 2026-01-28 18:54:53 | tmakdrl | create initial backend |
| **A** | 끝 | `a631aba` | 2026-03-06 15:04:03 | tmakdrl | add client center function(contact) |
| **B** | 시작 | `568d7dd` | 2026-03-07 13:17:12 | jaewooKim | [modified] share issue modified… |
| **B** | 끝 | `bdc653c` | 2026-05-15 14:35:40 | Aen | Merge branch 'dev' |
| **C** | 단일 | `9279136` | 2026-07-06 16:38:52 | tmakdrl | 참고 수정 |

- A 구간 내 본인 커밋 **34건**. `a631aba`(03-06) 다음 본인 커밋은 `9279136`(07-06) → **B 구간 본인 커밋 0건**.
- C는 그날의 **유일한 커밋**.

### 1-4. 빌드 · 테스트

```bash
node --version → v20.11.0     npm --version → 10.2.4
cd backend && npm ci   → rc=0, added 519 packages, 14 vulnerabilities (1 low, 5 moderate, 8 high)
npm test               → rc=0
                         Test Suites: 6 passed, 6 total
                         Tests:       40 passed, 40 total
                         Time:        0.44 s
```
**테스트 40개는 정적 카운트가 아니라 `npm test` 실행 결과.** 단 이 테스트는 전부 **C 구간 산물**(3장 참조).

---

## 2. 서류 단정 검증 (11개)

| # | 서류 단정 | 판정 | 근거구간 | 실제 확인 결과 | 근거 (명령·출력·파일:줄) |
|---|---|---|---|---|---|
| 1 | 초기 골격(구조·인증·공통 미들웨어·**배포 파이프라인**)을 혼자 세움 | **부분 일치 / 범위 다름** | A | 3/4는 `1500685` 단일 커밋에 존재. **배포 파이프라인만 없음** | `git log --diff-filter=A --reverse -- .github/workflows \| head -1` → `2026-02-06 e67cb99 tmakdrl test CI` (초기 골격 +9일) |
| 2 | 초기 골격 **45파일 / 4,386줄** | **정확히 일치** | A | `files=45 insertions=4386 deletions=0` | `git show --numstat --format="" 1500685 \| awk …` |
| 3 | 이후 추가 모듈도 같은 구조를 따름 | **일치** | A·B | news(02-01, A, 김정철)·chat(03-24, B, 조보근) 모두 `route/controller/service` 3분할 | `git ls-tree -r --name-only a631aba -- backend/src/modules` |
| 4 | 포인트 검사-쓰기 TOCTOU 사고 | **코드 확인 · 재현 성공. 단 "사고" 기록은 없음** | A | 취약 구조 존재 + 실측 재현(3장). 그러나 이 TOCTOU가 실제로 터진 사고 커밋·이슈는 없음 | `vote.service.js:18-32` (A) |
| 5 | `@@unique` 최종 방어선 + `P2002`→409 | **부분 일치 / 구간 갈림** | A·C | `@@unique`는 A에 존재. **`P2002`→409 매핑은 A에 없음 → 500** | `git log -S'P2002' --reverse --all` → `2026-07-06 9279136` **단 1건** |
| 6 | 인덱스 `votes` 3종·`point_history`·`balance_comments`·`attendances` 유니크 | **일치** | A | 4종 전부 A 시점 스키마에 실재 | Prisma 생성 DDL: `votes_partyId_idx`·`votes_createdAt_idx`·`votes_userId_createdAt_idx`·`point_history_userId_createdAt_idx`·`balance_comments_gameId_createdAt_idx`·`attendances_userId_date_key` |
| 7 | AWS EC2·ALB·SSM 배포 구성 | **부분 증명** | A | EC2 2대·SSM·OIDC 증명됨. **ALB·VPC·NAT·Route53은 IaC 0건 → 증명 불가** | `deploy.yml:15-17` / IaC 스캔 0건(3장) |
| 8 | GitHub Actions → SSM 경유, OIDC, SSH 키 없음 | **일치** | A | `permissions: id-token: write` + `role-to-assume` + `aws ssm send-command`. SSH 액션·키·시크릿 **0건** | `git show a631aba:.github/workflows/deploy.yml` 전문 |
| 9 | 포인트 증감 + `PointHistory` 원자적 처리 | **일치 (예외 1건 특정 완료)** | A | 6개 경로 전부 `$transaction`. **예외 = DOS** — 가드가 tx 밖 + DB 백스톱 없음 | `dos.service.js:99-105`(가드 밖) vs `:105-125`(tx 안) |
| 10 | 투표 브로드캐스트 SSE / 연결 제한 A엔 없음·C에 추가 | **일치** | A / C | SSE는 A에 존재. `streamLimiter`는 C 신설 | `git log -S'streamLimiter' --reverse --all` → `9279136` 단 1건 |
| 11 | merge 제외 236 중 40 (blame 64%) | **일치(커밋 수) / 비율은 제외** | A | 236·40·구간내 34 실측 일치 | 1-3 참조. **blame 64%는 역할 산정이라 재산정하지 않음**(지시서 제외항목) |

### 수치 인용 시 반드시 병기할 내역

| 서류 수치 | 내역 |
|---|---|
| **초기 골격 4,386줄** | `package-lock.json` **2,022** + `API.md` **549** = 2,571 제외 → **실소스 약 1,815줄** |
| **C 커밋 6,043줄** | **88%가 `package-lock.json`** (+5,338/−880). **백엔드 실소스는 +690/−145** (28파일) |

### #1 상세

`1500685`(01-28)에 프로젝트 구조·`auth` 모듈(4파일)·공통 미들웨어(`auth`/`error`/`validate`)·응답 유틸은 **한 커밋에 존재**. 그러나 `.github/workflows`는 이 커밋에 없고 **2026-02-06 `e67cb99`("test CI")가 최초**. 작성자는 동일(tmakdrl)이고 구간도 A이지만, **"초기 골격"에 배포 파이프라인을 포함시키면 시점이 어긋남.**

### #5 상세 (구간 함정)

A 시점 `error.middleware.js`는 36줄이며 **Prisma 에러 매핑이 전혀 없음**. `AppError.conflict()`(409)는 A에 존재하나 `P2002`를 자동 매핑하는 경로가 없어, 유니크 위반은 **비운영 에러 → 500**으로 나감. 밸런스 투표는 A에서 앱 레벨 선검증(`balance.service.js:105` → 400 "이미 투표한 사안입니다")으로 정상 중복을 막았고, DB 유니크는 **매핑되지 않은 백스톱**이었음.

### #9 상세 (예외 1건)

포인트+`PointHistory` 6개 경로(일반가입·OAuth가입·정당투표·출석·밸런스·DOS) **전부 `$transaction`**. auth의 비-tx `prisma.user.update` 2건은 비밀번호 변경(`:194`)·프로필 완성(`:358`)으로 포인트와 무관.

**예외 = DOS.** 쓰기 자체는 원자적이나 "이미 받았나?" 판정(`prisma.user.findUnique({ select: { hasTakenDos }})`)이 트랜잭션 **밖**이고, `hasTakenDos` 불리언에 **DB 제약이 없음**. 출석은 `@@unique([userId,date])`, 밸런스는 `@@unique([userId,gameId])`가 막지만 DOS는 백스톱이 없음.

---

## 3. 미해결 항목 현재 상태

| 항목 | 상태 | 구간 | 근거 |
|---|---|---|---|
| 정당 투표 TOCTOU 잔존 | **그대로 · 재현 성공** | A→HEAD | `git diff a631aba HEAD -- backend/src/modules/vote/vote.service.js` → 미사용 import `CACHE_TTL` 제거 **한 줄뿐**. 로직 무변경 |
| CI `continue-on-error: true` | **그대로 · 테스트 깨져도 배포됨** | A→HEAD | `.github/workflows.disabled/deploy.yml:55` + `deploy-backend: needs: [backend-ci]` |
| IaC 없음 | **0건 확인** | 전 이력 | tf/tfvars/cdk.json/cloudformation/Pulumi/serverless/ansible — 히스토리·현재 트리 모두 0. Dockerfile·compose 추적 0건 |
| 대시보드 전건 메모리 집계 | **잔존** | A·HEAD | `dashboard.service.js:77-97`(연령별), `:132~`(지역별) — `prisma.vote.findMany()`를 `where`·`take` 없이 전건 로드 후 `votes.forEach` 집계 |
| TLS 두 갈래 | **1차 분석 판단 정확** | A | `git show 0c2972c` → `backend/src/config/redis.js` **1파일 1줄**: `tls: config.redisUrl?.startsWith('rediss://') ? {} : undefined` |
| 테스트 부재(A) | **A·B 모두 0개, 현재 테스트 전부 C 산물** | A/B/C | `git ls-tree -r a631aba \| grep -iE "test\|spec"` → 백엔드 0건. 테스트 6파일·`jest.config.js`·`eslint.config.js` 전부 `9279136` 최초 등장 |

### 3-1. TOCTOU 실제 재현 (지시에 따라 임시 DB로 수행)

**재현 환경**
- 일회용 컨테이너 `openpoll-gate3-toctou` / `postgres:15` (15.19) / `127.0.0.1:55432`
- 기존 5432·6379(다른 프로젝트 컨테이너)는 **건드리지 않음**
- `show default_transaction_isolation` → **`read committed`** (1차 분석이 지목한 조건 그대로)
- 스키마: `git show a631aba:backend/prisma/schema.prisma` **무편집 사본**(sha256 `65cb9244449b3afd`, git 객체와 일치) → `npx prisma migrate diff --from-empty --to-schema-datamodel --script`로 **Prisma가 생성한 DDL** 적용. 손으로 쓴 SQL 없음

**한계 명시** — Express 앱을 기동한 것이 아니라 **Prisma가 발행하는 SQL 시퀀스를 psql 두 세션으로 재현**함. HTTP 상태코드는 실행값이 아니라 미들웨어 코드(확인함) + `23505`→`P2002` 매핑에서 **도출한 값**.

**4경로 비교표**

| 경로 | `@@unique` (A) | 앱 선검증 | 검증 위치 | 동시 2요청 실제 결과 | 에러코드 |
|---|---|---|---|---|---|
| **정당투표** `vote` | **없음** (비유니크 인덱스 3종) | 잔액만 검사 | **tx 안** | 🔴 **둘 다 성공 · 5P → −5P** | 없음(둘 다 정상 응답) |
| **출석** `attendance` | ✅ `attendances_userId_date_key` | 있음 | **tx 밖** | 🟢 **DB가 막음** — 1건만 성공(+30P) | `23505`→P2002→ **A:500 / C:409** |
| **밸런스** `balance` | ✅ `balance_votes_userId_gameId_key` | 있음 | **tx 밖** | 🟢 **DB가 막음** — 1건만 성공(+50P) | `23505`→P2002→ **A:500 / C:409** |
| **DOS** | **없음** (`hasTakenDos` 불리언) | 있음 | **tx 밖** | 🔴 **둘 다 성공 · +600P, history 2건** | 없음(둘 다 정상 응답) |

실측 출력: 정당투표 `points=-5 history=2 votes=2` / 출석 `ERROR 23505 attendances_userId_date_key` → `ROLLBACK`, `points=35 att=1` / 밸런스 `ERROR 23505 balance_votes_userId_gameId_key` → `ROLLBACK`, `points=55 bvotes=1` / DOS `points=605 history=2 hasDos=t`

**자연 발생 여부** — 강제 지연 없이 20건 동시 투표(초기 5P), 3회 반복:
```
run 1: 20 concurrent votes, start=5P -> final points=-95  votes=20
run 2: 20 concurrent votes, start=5P -> final points=-95  votes=20
run 3: 20 concurrent votes, start=5P -> final points=-95  votes=20
```
**20건 전부 통과.** 창을 벌려야 보이는 이론적 경합이 아니라 평범한 동시 요청에서 **재현율 100%**.

### 3-2. "포인트 차감 중복"이 넷 중 무엇인가 — 확정

**정당 투표.** 4경로 중 포인트가 **차감(−)** 되는 경로는 정당 투표(−5P) 하나뿐이며, 출석·밸런스·DOS는 전부 **지급(+)**.

단 재현 결과 실제로 뚫린 것은 둘:
- **정당투표** — *차감* 중복 → **잔액 음수 진입** (서류가 가리키는 대상)
- **DOS** — *지급* 중복 → **+600P 이중 수령** (차감이 아니므로 "포인트 차감"이라는 표현이 커버하지 못함)

출석·밸런스는 **DB 유니크가 실제로 막아냈으므로** 해당하지 않음.

### 3-3. 추가로 드러난 사실

- **워크플로는 삭제된 것이 아니라 이름이 바뀜.** `34c9804`(2026-05-15, Aen, **B**) — `.github/workflows/` → `.github/workflows.disabled/`, `1 file changed, 0 insertions(+), 0 deletions(-)`. 내용은 그대로.
- **`0c2972c`와 `2621f41`은 완전히 동일한 커밋.** 같은 날(02-09), 같은 메시지, 같은 파일, 같은 한 줄.
- `getOverallStats`는 B 구간 `21092a6`(03-23, Aen)에서 `vote.groupBy` 합산을 제거하고 `party.voteCount`만 쓰도록 변경됨. **연령별·지역별은 그대로.**
- `nginx/openpoll-frontend.conf:2`는 `listen 80 default_server;` 하나뿐 — 1차 분석대로 ALB 종단과 정합적이며 HTTPS 미적용의 반증이 아님.

---

## 4. 새로 발견한 것

### 4-1. 인증·인가

| 항목 | 위치 | 내용 | 구간 |
|---|---|---|---|
| 보호되지 않은 쓰기 엔드포인트 | — | **0건.** 모든 `POST`/`PATCH`/`DELETE`에 `authenticate`, 관리자 경로엔 `requireAdmin` | A·HEAD |
| `/api/dashboard/stats*` 3개 완전 공개 | `dashboard.route.js:18,20,22` | 인증·limiter 없이 전체 투표 통계 노출 | A·HEAD |
| `optionalAuth`가 만료·위조 토큰을 삼킴 | `auth.middleware.js:85-87` | `catch {}` → 만료 토큰 사용자가 "비로그인"으로 조용히 강등. 클라이언트가 만료를 인지할 신호 없음 | A·HEAD |
| `authenticate`가 요청마다 DB 왕복 | `auth.middleware.js:29-48` | `user` + `oauthAccounts` 조인 조회를 모든 인증 요청마다 수행 | A·HEAD |

### 4-2. 비밀정보 ★ (GATE 5에서 정정된 항목)

**실제 값이 담긴 env 파일이 커밋된 적 있음.** 최초 스캔(`.env` 파일명 패턴 + `AKIA`/`sk-`/`ghp_`/`xox` 형태)이 `backend/manual/env.txt`를 놓쳤고, PR #30 `[Security] Remove committed env secrets`를 통해 발견함.

| 시점 | 커밋 | 작성자 | 내용 | 구간 |
|---|---|---|---|---|
| 2026-01-29 | `22ada9c` "add explain" | **tmakdrl** | `backend/manual/env.txt` **최초 추가** (7키에 값) | A |
| 2026-02-05 | `1b5c90d` | 김정철 | **`ADMIN_PASSWORD`(10자) 추가** | A |
| 2026-02-05 | `dca81aa` (PR #30) | 김정철 | ADMIN_PASSWORD **제거** | A |
| 2026-07-06 | `9279136` | tmakdrl | `manual/` 폴더 전체 삭제 | C |

**값의 성격** (값 자체는 기록하지 않고 형태만):
- `DATABASE_URL` → `postgresql://<CREDS>@**localhost**:5432/openpoll?schema=public`
- `REDIS_URL` → `redis://**localhost**:6379`
- `CORS_ORIGIN` → `http://localhost:5173`
- `JWT_SECRET` → **빈 값**

→ **프로덕션 자격증명은 아니며 전부 로컬 개발값.** 실제 비밀 성격을 가진 것은 **`ADMIN_PASSWORD` 1건**(넣은 날 제거). 다만 **git 히스토리에 잔존하며 저장소 2곳이 공개 상태.**
→ **본인 확인(2026-09-06): ADMIN_PASSWORD가 커밋된 사실은 당시 인지하지 못했음.**

**그 외 스캔 결과**
- `.env` 파일 자체가 추적된 이력: **0건** (`backend/.gitignore:2`에 `.env`)
- `AKIA…` / `BEGIN … PRIVATE KEY` / `sk-…` / `ghp_…` / `xox…`: **0건**
- `.env.example` 값: **전부 플레이스홀더**

**하드코딩된 인프라 식별자** (`deploy.yml:15-17`, 공개 저장소):

| | EC2 backend | EC2 frontend | IAM Role ARN |
|---|---|---|---|
| **A** (`a631aba`) | `i-0c15dd1fafd976688` | `i-061633a495bdfeac2` | `arn:aws:iam::**174170816230**:role/OpenPoll-OIDC-Provider` |
| **HEAD** | `i-0ceae5344b4d831c6` | `i-004b238aed8d08454` | `arn:aws:iam::**303192503776**:role/OpenPoll-OIDC-provider` |

**AWS 계정 ID가 A→B 사이에 교체됨** (`ecec854`, 2026-03-08, 김정철, **B**). 자격증명은 아니나 두 계정 ID 모두 공개.

### 4-3. 동시성 — "중복이 곧 손해인 경로" 전수

3장 확정분(정당투표·DOS 뚫림 / 출석·밸런스 DB가 막음) 외 **3건 신규**:

| # | 경로 | 위치 | 구조 | DB 방어 | 결과 | 구간 |
|---|---|---|---|---|---|---|
| a | **댓글 좋아요 토글** | `balance.service.js:299-328` | **트랜잭션 없음.** read → 있으면 `delete`, 없으면 `create` | `@@unique([userId,commentId])` | 중복 생성은 막힘. 동시 토글 시 `P2002` 또는 `P2025` → **A:500 / C:409·404**. 포인트 없어 금전 손해 없음, 상태 불일치만 | A·HEAD |
| b | **OAuth 가입** | `auth.service.js:291-306` → `:309` | 탈퇴 이력 조회·**삭제가 tx 밖**, 가입은 tx 안 | `oauth_accounts`·`users.email` unique | +500P 중복 지급은 **막힘**. 단 `withdrawnOauth.delete` 후 tx 실패 시 **탈퇴 이력만 소실** | A·HEAD |
| c | **이메일 인증 코드** | `auth.service.js:36-45` | `redis.ttl()` 검사 → `redis.setex()` — **비원자적** | 없음 | 🔴 **동시 2건 둘 다 통과 → 메일 2통 발송 + 코드 덮어쓰기.** 손해 = 메일 발송 비용 | A·HEAD |

(c) 부가 관찰:
- 원자적 대안은 `SET key val NX EX 300`. **같은 저장소의 뉴스 분산 락(`news/jobs/redisGuard.js`, 김정철)이 이미 `SET NX PX`를 사용** — 도구는 있으나 이 경로엔 쓰이지 않음.
- 코드 생성이 `Math.random()`(`auth.service.js:42`) — 암호학적 난수 아님.

**"중복이 곧 손해" 최종 대장**

| 경로 | 손해 | 방어 | 동시 2요청 결과 |
|---|---|---|---|
| 정당투표 (−5P) | 잔액 음수 | 없음 | 🔴 뚫림 (실측 −5P / 버스트 −95P) |
| DOS (+300P) | 이중 지급 | 없음 | 🔴 뚫림 (실측 +600P) |
| **이메일 코드 발송** | **메일 비용** | **없음** | 🔴 **뚫림 (신규)** |
| 출석 (+30P) | 이중 지급 | `@@unique` | 🟢 막힘 |
| 밸런스 (+50P) | 이중 지급 | `@@unique` | 🟢 막힘 |
| 일반·OAuth 가입 (+500P) | 이중 지급 | email·oauth `@@unique` | 🟢 막힘 |
| 좋아요 토글 | 상태 불일치 | `@@unique` 부분 | 🟡 금전 손해 없음 |

### 4-4. 트랜잭션 경계 · N+1 · 페이징

**N+1은 발생하지 않음.** `backend/src/modules/**/*.service.js` 전수에서 **반복문 안의 쿼리 0건**. 관계 데이터는 전부 배치 조회:
- `getComments`(`balance.service.js:210-262`) — `include`로 `replies`+`user`+`_count.likes`를 한 번에, 작성자 투표는 `findMany({ userId: { in: [...] } })` **배치 1회**, 내 좋아요도 배치 1회
- `getGames`(`:8-26`) — `_count.comments` + `balanceVote.findMany({ gameId: { in: [...] } })` 배치 1회

> **`확인 불가`**: Prisma가 `include` 관계를 몇 개의 SQL로 발행하는지는 **쿼리 로그로 실측하지 않음.** 확정한 것은 "애플리케이션 코드에 루프 내 쿼리가 없다"까지.

**대신 페이징 부재가 실제 문제.** `findMany` 호출 **20곳 중 `take`가 있는 곳은 4곳**(news 2, chat 1, `user.getPointHistory` 1):

| 위치 | 내용 | 구간 |
|---|---|---|
| `balance.service.js:210` `getComments` | 한 게임의 댓글+대댓글 **전건** 로드, 페이징 없음 | A·HEAD |
| `balance.service.js:8` `getGames` | 게임 **전건** 로드 | A·HEAD |
| `dashboard.service.js:77,132` | `vote` **전건** 로드 후 JS 집계 | A·HEAD |

트랜잭션 밖에 남은 쓰기 경로는 4-3의 3건.

### 4-5. SSE

정리 로직은 존재 — `dashboard.controller.js:33-36`에서 `req.on('close')` → `clearInterval` + `removeClient` (A부터 동일).

| 항목 | 내용 | 구간 |
|---|---|---|
| A와 C의 차이 | **컨트롤러·서비스 코드가 완전히 동일.** C가 바꾼 것은 라우트의 `streamLimiter` 한 줄뿐 | A→C |
| 누수 가능 경로 | `dashboard.service.js:22-28` — `try { client.write(data) } catch { clients.delete }`. 죽은 소켓 write는 **동기 throw가 아니라 `false` 반환/비동기 `error` 이벤트**라 이 catch는 거의 걸리지 않음. `res.on('error')` 핸들러 없음 | A·HEAD |
| **`streamLimiter`가 막는 것의 실제 범위** | `windowMs: 60초 / max: 30` = **분당 신규 연결 *시도* 30회 제한. 동시 연결 수 상한이 아님.** 천천히 열고 닫지 않는 클라이언트는 무제한 누적 가능 | C |
| 재연결 | 서버측 `retry:`·`Last-Event-ID` 처리 없음. 재연결마다 `init`으로 전체 통계 재전송 | A·HEAD |

> 1차 분석 3장·6-5는 이를 "SSE **연결 수** 제한"으로 기술했으나, 코드는 **연결 rate 제한**임.

### 4-6. 에러 처리

**프로덕션 정보 유출 경로 없음 — 안전 쪽으로 실패함.** `config/index.js:13` `isDev: process.env.NODE_ENV === 'development'` — 프로덕션에서 `NODE_ENV`가 비어 있어도 `isDev=false`라 스택이 나가지 않음 (A·HEAD 동일).

| 항목 | 내용 | 구간 |
|---|---|---|
| 무조건 로깅 | `error.middleware.js:5` `console.error('Error:', err)` — 4xx 운영 에러까지 전부 스택 로깅. HEAD는 `if (!error.isOperational)`로 축소 | A |
| Prisma 미매핑 | 유니크 위반이 500 (2장 #5) | A |
| 구조적 로깅 부재 | `backend/src`에 `console.*` **35곳**. 요청 ID·상관관계 ID 없음 | A·HEAD |

### 4-7. 그 외

| 항목 | 위치 | 내용 | 구간 |
|---|---|---|---|
| 배포마다 seed 실행 | `scripts/deploy-backend.sh:79` | `npx prisma db seed`를 매 배포마다 실행 (5-3 참조) | A·HEAD |
| `validateConfig()` 실제 호출됨 | `server.js:7` | 1차 분석 6-3의 "기동 시 환경변수 검증" 주장 **확인**. `DATABASE_URL`·`JWT_SECRET`·`JWT_REFRESH_SECRET`·`SMTP_USER`·`SMTP_PASS` 누락 시 부팅 실패 | A·HEAD |

---

## 5. 개발 과정에서 있었던 일

### 5-1. 커밋 이력이 말해주는 것

**동일 커밋 2회**

| 반복 | 커밋 | 내용 |
|---|---|---|
| **"add tls option" ×2** | `0c2972c` · `2621f41` (둘 다 2026-02-09) | **완전히 동일한 diff** — `redis.js` 한 줄. 같은 한 줄을 두 번 커밋 |
| "test CI/CD" ×2 | `fa30692` · `4c0bb88` (2026-02-06) | 메시지 동일 |

**CI/CD 시행착오 클러스터 (A)** — `revert`/`rollback` 메시지 커밋은 **0건**이나, 반복 커밋 형태로 남음:
```
02-06  test CI → test CI2 → test CI/CD → test CI/CD          (4건, 하루)
02-09  add tls option → add tls option                        (2건, 동일 diff)
02-11  add git safe.directory → add Node.js PATH
       → modify test-1 → -2 → -3 → -4 → -5 → -6              (8건, 하루)
02-12  modify scripts → add pm2 save to be script             (2건)
```
**본인 A 구간 34커밋 중 16건이 배포 파이프라인 시행착오** (1차 분석은 "17개"라 기재).

**A 구간에서 본인이 가장 자주 만진 파일**
```
8회  backend/API.md
6회  frontend/openpoll/src/pages/home/components/HeroSection.tsx   ← 프론트 파일
6회  backend/prisma/seed.js
6회  backend/prisma/schema.prisma
5회  scripts/deploy-frontend.sh · scripts/deploy-backend.sh
5회  backend/src/modules/auth/auth.route.js
```
`API.md` 8회는 Swagger 없이 손으로 명세를 유지한 결과.

**삭제된 파일**: `backend/.env.example`(3회), `backend/manual/{env,init,summary}.txt`, `backend/explain.txt`

**마감 직전** — A 마지막 날 2026-03-06 `a631aba`(contact) 직후 **PR #83이 생성 8초 만에 머지**(06:24:21 → 06:24:29).

**커밋 메시지 길이** — 상위 6개가 **전부 조보근(Aen)**. 본인 메시지는 `add explain`, `참고 수정` 등 짧고 설명 없음.

### 5-2. 남아 있는 기록

#### PR — 78건, 본인 PR 16건 전부 리뷰 0건

`/repos/P2P-J/OpenPoll/pulls/{n}/reviews` 및 `/issues/{n}/comments` 조회:
```
PR #3 #5 #6 #7 #10 #17 #37 #47 #48 #56 #60 #72 #77 #83 #88 #92
→ 전부  reviews=0  issue_comments=0
```
PR 본문에 팀 템플릿(`Reviewers 설정`, `Assignees 본인으로 설정` 체크박스)이 있으나 실제 리뷰는 오가지 않았고, 대부분 생성 후 수 초~수 분 내 머지됨.

**브랜치 마찰** — `dev` → `be/develop` 동기화 전용 PR만 6건(#45·#47·#48·#60·#88·#92, 대부분 본인 작성).

#### Issue — 17건. ★ Issue #89가 핵심

**Issue #89 「CTO님께 받은 피드백 정리(이것도 이슈 사항이 아닐까?)」** (2026-03-10, 작성자 = lovejg 본인, open)
→ **본인 확인(2026-09-06): 프로그래머스 CTO에게 직접 받은 피드백이며, 별도 파일로 원본이 존재함.**

CTO 지적이 이번 재분석 결과와 거의 정확히 일치함:

| CTO 지적 (2026-03-10) | 본 재분석 실측 |
|---|---|
| "`castVote` 함수에서 동시성 문제. 동시 요청 시 동일한 user point를 가져옴. `SELECT ... FOR UPDATE`를 쓰거나 트랜잭션 내에서 포인트를 먼저 줄이는 UPDATE로 lock" | **3-1에서 재현 — 20/20 성공, 잔액 −95P** |
| "대시보드에서 투표 테이블을 전부 읽어 집계. redis 데이터가 지워졌을 때 장애 가능. `GROUP BY` 또는 통계 테이블" | **3장에서 잔존 확인** (`dashboard.service.js:77,132`) |
| "SSE를 로컬 메모리 Set에 저장. 서버 2대 이상이면 다른 서버 클라이언트에 broadcast 안 됨. Redis pub/sub 필요" | **4-5에서 확인** (`clients = new Set()`) |
| "`req.body.email \|\| req.ip`는 이메일만 바꾸며 대량 요청 시 취약. email과 ip limiter를 **둘 다** 둬야 함" | 1차 분석 4-3의 keyGenerator |
| "API 명세 수기 수정 대신 Swagger" | `API.md` 8회 수정과 대응 |
| "`console.log`/`console.error` 대신 Winston, Sentry" | **4-6에서 `console.*` 35곳 확인** |
| (프론트) "밸런스 게임 댓글을 한 번에 모두 가져옴. 페이지네이션 적용하자" | **4-4에서 확인** (`getComments` 전건 로드) |
| (프론트) "Access Token을 Local Storage에 보관하면 XSS에 취약. HttpOnly·Secure 쿠키 권장" | 1차 분석 6-2의 약점 2와 동일 |

**본인이 2026-03-11에 답글로 수정 계획을 기재함:**
> 1. `$queryRAW`로 `SELECT ... FOR UPDATE` → row-level exclusive lock
> 2. `$queryRAW`로 `CASE WHEN + GROUP BY` → DB에서 직접 집계
> 3. Pub/Sub 전용 subscriber Redis 인스턴스 추가 + 로컬 clients 순회 대신 `PUBLISH`
> 4. 단일 limiter를 IP 기반 + 이메일 기반 두 개로 분리
> 5·6은 백엔드 상의 후 처리 예정

🔴 **이 4가지 중 코드에 반영된 것은 없음.** `vote.service.js`는 A→HEAD 무변경, 대시보드 전건 집계 잔존, `clients` Set 그대로, limiter는 조보근이 `ipKeyGenerator`로 교체했을 뿐 이중 분리 아님. 저장소에 `$queryRaw`·`subscribe`·`PUBLISH` 사용처 없음.

**날짜 주의** — 본인 코드 기여는 03-06에 종료됐으나, 이슈 작성(03-10)·답글(03-11)은 **그 이후**. 코드 기여는 멈췄고 논의에는 참여함 (**B 구간**).

기타: 본인이 연 이슈 4건(#89, #80, #16「유료화」, #15「Open Poll 고도화 사항들」), #81에 댓글 2건. **Issue #90「[백엔드] 배포 후 수정 사항」**(2026-03-10, 조보근)은 PM2·마이그레이션·helmet·trust proxy·rate limiting 추가 내역을 정리한 장문 문서로, B 구간 백엔드 보강의 근거.

#### TODO·주석 처리 코드·브랜치

- `TODO`/`FIXME`/`HACK`/`XXX`: **0건**
- 의미 있는 주석 2건: `auth.service.js:328` "나중에 일반 로그인과 소셜 연동 기능이 생길 수 있으니 이메일 중복 체크", `contact.service.js:17` "건의사항 이메일 전송 (일단 단방향)"
- **주석 처리된 코드 블록: 0건**
- 브랜치: 로컬은 `main` 하나. 원격 나열은 **`재현 불가`**(`ls-remote` 차단). PR 데이터에서 `dev`·`be/develop`·`fe/develop`·`features/b/aiSummaryMarkdown-mod` 사용 확인.

#### `.env.example` 생몰 이력

| 시점 | 커밋 | 작성자 | 정황 | 구간 |
|---|---|---|---|---|
| 01-28 | `1500685` | tmakdrl | 최초 추가 (17줄) | A |
| 01-29 | `33565fe` | Aen | **삭제 — 의도적이지 않음.** "프론트엔드 API 연동" 커밋에 딸린 부수 피해 (같은 커밋이 `.claude/settings.local.json`도 추가) | A |
| 01-29 | `3b58392` | Aen | **복구.** 메시지 "Everything up-to-date", `.claude/settings.local.json` 제거와 함께 되돌림 | A |
| **02-19** | **`0003890`** | **tmakdrl** | **삭제 (20줄)** — "modify security issue and add email authorization" | A |
| 07-06 | `9279136` | tmakdrl | 부활 | C |

**`0003890`에서 왜 지웠는지 — 정황은 있으나 코드만으로는 확정 불가.**

같은 커밋의 보안 변경은 명확함:
```diff
-app.use(express.json());              +app.use(express.json({ limit: '10kb' }));
-const requiredEnvVars = ['DATABASE_URL','JWT_SECRET'];
+const requiredEnvVars = ['DATABASE_URL','JWT_SECRET','JWT_REFRESH_SECRET','SMTP_USER','SMTP_PASS'];
+  refreshSecret: process.env.JWT_REFRESH_SECRET,     ← access/refresh 시크릿 분리
+  smtp: { host, port, user, pass, from }             ← 이메일 인증 도입
+  EMAIL_VERIFY: 'email:verify:',  EMAIL_VERIFY: 60*5
```
그리고 **삭제된 `.env.example`의 키 목록에 `ADMIN_PASSWORD`가 포함돼 있었음.** 2주 전(02-05) 같은 팀원이 `manual/env.txt`에서 ADMIN_PASSWORD를 제거한 보안 PR(#30) 직후 맥락.

→ "관리자 계정 키 이름이 노출된 예시 파일을 없앤 것"으로 **읽히나**, 커밋 메시지·PR 본문 어디에도 명시적 이유가 없음. → 5-5 질문 목록에 유지.

**부수 사실** — 이 삭제로 **02-19 ~ 03-06(A 잔여) 및 B 구간 전체에 `.env.example`이 부재**했음. 로컬 환경 세팅 참조가 저장소에 없는 상태.

### 5-3. 코드에서 읽히는 판단

| 판단 | 무엇을 하려 했나 | 어떻게 풀었나 | 대가 |
|---|---|---|---|
| 모듈 MVC 골격 | 도메인 6개 + 프론트 4명 상대로 API 계약 고정 | `route → controller → service` + 공통 미들웨어·응답 유틸 | 포인트 지급 로직이 5개 서비스에 **복제**. 공용 `awardPoints()`가 없어 DOS만 가드가 빠진 것을 아무도 잡지 못함 |
| SSE 채택 | 단방향 지지율 푸시 | 모듈 스코프 `Set`에 `res` 보관 + 30초 heartbeat | **단일 프로세스 종속.** CTO가 동일 지적. `instances: 1`이라 운영 중엔 발현 안 함 |
| Redis 다목적 | 캐시·refresh·이메일코드·분산락 | 키 네임스페이스로 분리(`config/redis.js`) | 용도 간 간섭 없음. 단 **분산락만 원자적(`SET NX PX`)이고 이메일 코드는 `ttl`→`setex` 비원자** |
| 포인트 이력 테이블 | 감사 추적 | `PointHistory` 별도 테이블, 증감과 항상 동반 | 모든 경로가 2-write 트랜잭션 필요 → 6곳 중 6곳 지켜짐 |
| SSM Parameter Store | CI에 장기 키 미보관 | `deploy-backend.sh`가 `/openpoll/prod`에서 `.env` 생성 | 로컬 개발과 경로가 갈림. **A 구간 후반 내내 `.env.example` 부재**로 로컬 셋업 참조가 저장소에 없음 |
| SSH 대신 SSM Send Command | private subnet 유지 | OIDC → IAM Role → `ssm send-command` | 러너에서만 검증 가능 → **16건의 시행착오 커밋** |
| Prisma `migrate deploy` | 운영 안전 | 배포 스크립트에서 `deploy` 사용 | 적절 |
| 배포마다 `db seed` | 정당·DOS 기준 데이터 보장 | `deploy-backend.sh:79` | **아래 seed 위험 상시 노출** |

#### seed 멱등성 (배포마다 `npx prisma db seed` 실행)

`prisma/seed.js`는 **혼합**:

| 대상 | 방식 | 두 번 돌리면 |
|---|---|---|
| `party` | `upsert({ where: { name } })` — `update`는 color·order만 | 🟢 멱등. **기존 `voteCount` 보존** |
| **`dosQuestion`** | **`deleteMany()` → `create` 루프** | 🔴 **전삭제 후 재생성. `id`가 매 배포마다 새로 발급** |
| `dosResultType` | `upsert({ where: { id } })` | 🟢 멱등 |
| `user`(admin) | `upsert` | 🟢 멱등 |
| **`party` 정리 (HEAD 추가분)** | **`deleteMany({ where: { name: { notIn: partyNames } } })`** | 🔴 **시드 목록에 없는 정당 삭제** |

두 가지 위험이 코드에서 읽힘:
1. **`dosQuestion` 전삭제·재생성** — 배포마다 질문 id가 바뀜. 현재 스키마상 `DosQuestion`을 FK로 참조하는 테이블이 없어 즉시 깨지지는 않음.
2. **`party.deleteMany({ notIn })` + Cascade** — `schema.prisma:85`가 `party Party @relation(..., onDelete: Cascade)`. 정당 이름이 바뀌거나 시드 목록에서 빠지면 **해당 정당의 `votes` 레코드가 전부 함께 삭제됨.** 배포 스크립트가 이를 자동 실행함.

**이중 카운트 버그의 뿌리** — seed가 정당에 초기 투표수를 심음:
```js
{ name: '더불어민주당', voteCount: 475 }, { name: '국민의힘', voteCount: 400 },
{ name: '조국혁신당', voteCount: 100 }, { name: '개혁신당', voteCount: 88 },
{ name: '기타/무당층', voteCount: 187 }
```
3장에서 확인한 `21092a6`의 삭제된 주석 *"Party.voteCount(**초기 베이스**) + 실제 Vote 레코드 수를 합산"* 이 이 값을 가리킴. `Party.voteCount`를 단일 진실 출처로 못 박지 못한 이유가 이 초기값에 있음.
→ **본인 확인(2026-09-06): 475/400/100/88/187은 임의 데모값이며 실제 여론조사 수치가 아님.**

### 5-4. C 구간 `9279136`(2026-07-06)에서 고친 것

```bash
git show --numstat --format="" 9279136 | awk '...'
  backend  :  29 files  +6028  -1025
  frontend :  58 files  +10    -2304
  other    :   1 files  +3     -0     (.gitignore)
  TOTAL    :  88 files  +6041  -3329
```
**락파일 분리 시:**
```
  backend 실소스 : 28 files  +690  -145
  package-lock   :            +5338 -880      ← backend 삽입의 88%
```

**백엔드에서 고친 것 (29파일)**

| 분류 | 파일 |
|---|---|
| **신규 추가** | `tests/` **6개 전부**, `jest.config.js`, `eslint.config.js`, `.env.example`(부활), `README.md` |
| **삭제** | `manual/env.txt`, `manual/init.txt`, `manual/summary.txt` ← 커밋된 env 파일 정리 |
| **리네임** | `news/AI/` → `news/ai/` (3파일, 대소문자 통일) |
| **수정** | `error.middleware.js`(**P2002·P2025·P2003 매핑 신설**), `dashboard.route.js`(**streamLimiter 신설**), `chat.route.js`, `auth.route.js`, `validate.middleware.js`, `auth.middleware.js`, `config/index.js`, `balance.service.js`, `vote.service.js`(미사용 import 제거), `user.service.js`, `news.service.js`, `auth.service.js`, `auth.validation.js`, `balance.controller.js` |

**프론트엔드에서 한 것 (58파일) — 사실상 전부 삭제**
`+10 / −2304`. `atoms/` 26개 삭제, `pages/attendance/` 8개 삭제, `molecules/` 4개, `pages/components/` 2개, 배럴 파일 4개(`types/index.ts`·`shared/index.ts`·`components/index.ts`·`pages/index.ts`) 삭제. 수정은 `dos/` 5개, `shared/utils/` 2개, `api/client.ts`, `App.tsx`. **미사용 코드 제거이며 기능 변경 아님.**

**A 구간에는 없었는데 C에서 생긴 것**: 테스트 6파일·Jest·ESLint·`P2002`→409 매핑·`streamLimiter`·백엔드 README·`.env.example`(부활)

**서류 표현 「백엔드 품질 정비」 대조** (사실 기록만):
- 백엔드 부분에 한해서는 내용이 일치함 — 테스트·린트·에러 처리·env 정리 전부 백엔드.
- 이 커밋의 **파일 수 66%(58/88)는 프론트엔드**이며, 삭제 줄 수(2,304)가 백엔드 실소스 변경(+690/−145)보다 큼.
- **"6,043줄 변경"을 그대로 인용할 경우 88%가 `package-lock.json`.**

### 5-5. 질문 목록 — 코드만으로는 알 수 없는 것

**✅ 답변됨 (본인 확인, 2026-09-06)**

| # | 질문 | 답변 |
|---|---|---|
| 1 | CTO 피드백(Issue #89)의 출처 | **프로그래머스 CTO에게 직접 받음.** 원본이 별도 파일로 존재 |
| 2 | `ADMIN_PASSWORD` 커밋 사실을 인지했는가 | **인지하지 못했음** |
| 3 | seed의 `voteCount` 475/400/100/88/187의 출처 | **임의 데모값.** 실제 여론조사 아님 |
| 4 | `vote`·`dos` 라우트에 rate limiter가 없는 것은 의도인가 | **의도가 아니라 누락** |

**미해결 — 본인만 답할 수 있는 것**

5. **Issue #89에 2026-03-11 적은 수정 계획 4가지(FOR UPDATE, GROUP BY, Pub/Sub, limiter 이중화)가 왜 코드에 반영되지 않았나?** 별도 브랜치에 작업이 있었나, 계획만 기록하고 하차했나?
6. `0003890`에서 **`.env.example`을 왜 삭제했나?** `ADMIN_PASSWORD` 키 노출 때문인가, 다른 이유인가?
7. **`.env.example` 없이 02-19 ~ 03-06(및 B 구간) 팀원들은 로컬 환경을 어떻게 세팅했나?** 별도 채널로 공유했나?
8. **`0c2972c` / `2621f41` 동일 커밋 2회**는 왜 발생했나? (리베이스·체리픽 사고? 수동 재커밋?)
9. `backend/manual/`(env.txt·init.txt·summary.txt)의 **용도**는? 팀 내부 문서였나?
10. **PR 78건 전부 리뷰 0건** — 팀에 코드 리뷰 문화가 없었나, 디스코드/오프라인에서 대체했나?
11. 백엔드 담당인데 **`HeroSection.tsx`를 6회 수정**한 이유는?
12. **PR #7 「Rollback」(2026-01-29)** 에서 무엇을 되돌렸나?
13. `dev` / `be/develop` **동기화 전용 PR만 6건**인데, 브랜치 전략은 누가 정했고 왜 그 마찰이 생겼나?
14. seed의 **`party.deleteMany({ notIn })` + Cascade**로 실제 투표가 삭제된 적이 있었나? (운영 중 정당 이름 변경 이력이 있었는가)

---

## 6. 재현하지 못한 것

| 항목 | 상태 | 사유 |
|---|---|---|
| 주소 3번(`WEB3_4_OpenPoll_BE`)의 private/미존재 구분 | **확인 불가** | 미인증 404는 구분 불가. `gh` CLI 미설치 |
| `git ls-remote` 3주소 | **재현 불가** | WSL에서 git-over-HTTPS 타임아웃(`rc=124`, 40s×3). `curl https://github.com/` 는 `http=200` → 원격 비교는 GitHub API로 대체 |
| 원격 브랜치 목록 | **재현 불가** | 위와 동일. PR 데이터로 브랜치명만 간접 확인 |
| HTTP 상태코드 실측(A:500 / C:409) | **재현 불가** | Express 앱 미기동. 미들웨어 코드 + `23505`→`P2002` 매핑에서 **도출**. end-to-end 실행 아님 |
| Prisma `include`의 실제 발행 쿼리 수 | **확인 불가** | 쿼리 로그로 실측하지 않음. "루프 내 쿼리 0건"만 확정 |
| A 구간 실제 운영 사고 발생 여부 | **확인 불가** | 구조적 로깅·모니터링 부재. 코드상 가능성만 증명 |
| TOCTOU가 실제로 터진 사고 커밋 | **없음** | `21092a6`(투표 2표 중복 카운트)은 별개 버그(대시보드 이중 합산) |

---

## 7. 작업 후 저장소 상태

```bash
$ git status --porcelain
?? TASKS_재분석_OpenPoll.md
?? docs/INTERVIEW_NOTES.md
?? 면접준비_02_OpenPoll.md
?? FINDINGS_OpenPoll.md      ← 본 문서

$ git diff --stat ; git diff --cached --stat
(빈 출력 — 추적 파일 수정 0건)

$ git stash list
stash@{0}: On main: 문체 통일 작업 (재분석 전 보관)
```

- **저장소 추적 파일 수정 0건.** 조사 전용으로 수행함.
- 재분석 시작 시점에 이미 존재하던 `README.md`·`backend/README.md`의 수정(직전 세션의 문체 통일 작업)은 지시에 따라 **`stash@{0}`에 보관**했고 복원하지 않음.
- `backend/node_modules/`가 GATE 1의 `npm ci`로 생성됨. `backend/.gitignore:1`의 `node_modules/`로 추적 제외.
- 미추적 파일 `docs/INTERVIEW_NOTES.md`는 본 작업이 생성한 것이 아니며 원래 존재하던 파일.

### 재현용 리소스 정리

| 대상 | 처리 |
|---|---|
| 컨테이너 `openpoll-gate3-toctou` | **삭제 완료** (`docker rm -f`). 포트 55432 해제 확인 |
| 테스트 DB `gate3` | 컨테이너와 함께 소멸 |
| 기존 codexray/bengo 컨테이너 | **손대지 않음** |
| `postgres:15` 이미지 (445MB) | **남아 있음** — 본 작업 중 pull. 제거하려면 `docker rmi postgres:15` |
| 스크래치 산출물 | 세션 스크래치패드에만 존재. 저장소 밖 |
