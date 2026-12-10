# 실시간 연동 + 공개 배포 따라 하기 (Firebase + GitHub Pages)

이 예제는 **파일 2개**(`index.html`, `database.rules.json`)로 아래를 구현합니다.

- TV / 휴대폰 / 관리자 화면을 **한 주소에서 `#tv`, `#mobile`, `#admin`으로 구분**
- TV의 QR 코드를 스캔하면 휴대폰이 같은 사이트의 `#mobile`로 열림
- 휴대폰에서 투표하면 TV 숫자가 **새로고침 없이** 바뀜
- 관리자만 단계를 바꿀 수 있음 (Firebase 로그인 + 규칙으로 잠금)
- GitHub Pages로 **누구나 접속 가능한 주소**에 배포

> 메뉴 이름은 Firebase 콘솔 업데이트에 따라 조금 다를 수 있습니다. 비슷한 이름을 찾으면 됩니다.

---

## 0단계. 준비물
- Google 계정 (Firebase용)
- GitHub 계정 (Pages용)
- 브라우저 (Chrome 권장)
- 로컬 테스트용 Python (`py` 또는 `python` 명령이 되면 OK)

---

## 1단계. Firebase 프로젝트 만들기
1. https://console.firebase.google.com 접속 → **프로젝트 만들기**
2. 이름 입력(예: `halloween-demo`) → Google 애널리틱스는 **끄기** → **프로젝트 만들기**

## 2단계. 웹 앱 등록하고 설정값 복사
1. 프로젝트 개요 화면에서 **`</>` (웹) 아이콘** 클릭
2. 앱 닉네임 입력 → **앱 등록** (Hosting 설정은 체크하지 않아도 됨)
3. 화면에 나오는 `firebaseConfig` 값을 복사해 두기
4. `index.html`을 열어 **STEP A 부분**의 `YOUR_...` 값들을 전부 교체

```js
const firebaseConfig = {
  apiKey: "AIza....",                 // ← 복사한 값
  authDomain: "xxx.firebaseapp.com",  // ← 복사한 값
  databaseURL: "https://xxx-default-rtdb.firebaseio.com", // ← 3단계에서 확인
  projectId: "xxx",
  appId: "1:....:web:...."
};
```

> `databaseURL`이 없으면 3단계에서 DB를 만든 뒤 화면 상단에 보이는 `https://...firebasedatabase.app` 주소를 그대로 넣으면 됩니다.

## 3단계. Realtime Database 만들기
1. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
2. 위치 선택(예: 싱가포르 `asia-southeast1`) → **잠금 모드로 시작**
3. 생성 후 상단의 **데이터베이스 URL**을 확인 → 2단계의 `databaseURL`과 같은지 맞추기

## 4단계. 로그인 방법 켜기 (익명 + 이메일)
1. 왼쪽 메뉴 **빌드 → Authentication → 시작하기**
2. **로그인 방법** 탭 → **익명** 사용 설정 → 저장 (휴대폰 투표용)
3. **이메일/비밀번호** 사용 설정 → 저장 (관리자용)

## 5단계. 관리자 계정 만들기
1. Authentication → **사용자** 탭 → **사용자 추가**
2. 관리자 이메일과 비밀번호 입력 → 추가
3. 목록에 생긴 사용자의 **UID**(긴 문자열)를 복사해 두기

## 6단계. "이 사람이 관리자다" 표시하기
1. Realtime Database → **데이터** 탭
2. 루트(최상위)에서 **+** 클릭 → 이름 `admins`, 값은 비워두고 추가
3. `admins` 아래에 **+** → 이름에 5단계의 **UID**, 값 `true` 입력

최종 모양:
```
admins
  └ (내 관리자 UID) : true
```

> 이 목록은 규칙에서 "관리자인지"를 확인할 때 씁니다. 코드에 비밀번호나 PIN을 넣지 않고, **로그인 + 이 목록**으로 판단합니다.

## 7단계. 보안 규칙 붙여넣기
1. Realtime Database → **규칙** 탭
2. 기존 내용을 지우고 `database.rules.json` 파일 내용을 그대로 붙여넣기
3. **게시** 클릭

> 잠금 모드(기본 규칙)는 아무도 읽고 쓰지 못하므로, 규칙을 붙여넣어야 동작합니다.
> 기본 규칙 설명: 누구나 `game` 값을 **읽기** 가능 / 관리자만 `game/stage` **쓰기** 가능 / 각 사용자는 **자기 uid 칸**에만 투표 가능.

## 8단계. 승인된 도메인 추가 (배포 주소 허용)
Firebase 로그인은 허용된 도메인에서만 동작합니다.
1. Authentication → **설정** 탭 → **승인된 도메인**
2. `localhost`는 기본으로 있음
3. **도메인 추가** → `본인계정.github.io` 입력 → 추가

> 이걸 빼먹으면 배포 후 `auth/unauthorized-domain` 에러가 납니다.

## 9단계. 로컬에서 먼저 테스트
폴더(`index.html`이 있는 곳)에서 터미널을 열고:

```bash
py -m http.server 8000
```
(또는 `python -m http.server 8000`)

브라우저 창을 **2개** 여세요.
- 창 1: http://localhost:8000/index.html#tv
- 창 2: http://localhost:8000/index.html#mobile → **투표하기** 클릭
- 창 1의 "투표 수"가 **바로 올라가면** 실시간 연동 성공
- http://localhost:8000/index.html#admin → 관리자 이메일로 로그인 → **+1 단계** → 창 1의 숫자가 바뀌면 성공

확인 포인트:
- 관리자 로그인 후 **+1 단계**가 되고, 사용자 계정(폰)은 단계를 바꿀 수 없어야 정상 (실패 메시지가 뜸)

## 10단계. GitHub Pages로 공개 배포
1. GitHub에서 새 **public** 저장소 생성 (예: `halloween-demo`)
2. 이 폴더의 파일을 업로드 (`index.html`, `database.rules.json`, `README.md`)
   - 명령줄을 쓴다면:
     ```bash
     cd halloween-firebase-example
     git init
     git add .
     git commit -m "init"
     git branch -M main
     git remote add origin https://github.com/본인계정/halloween-demo.git
     git push -u origin main
     ```
3. 저장소 **Settings → Pages**
4. **Source: Deploy from a branch** → Branch `main` / `/ (root)` → **Save**
5. 1~2분 뒤 표시되는 주소 확인: `https://본인계정.github.io/halloween-demo/`

## 11단계. 공개 주소로 최종 확인
- `https://본인계정.github.io/halloween-demo/#tv` → TV 화면, QR 표시
- 휴대폰 카메라로 QR 스캔 → `#mobile` 열림 → 투표 → TV 숫자 변경 확인
- 관리자 주소에서 로그인 → 단계 변경 확인

---

## 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| 화면에 아무 값도 안 나옴 | `firebaseConfig` 값을 안 바꿨거나 `databaseURL` 오타. F12 콘솔 확인 |
| `auth/unauthorized-domain` | 8단계 승인된 도메인에 배포 주소 추가 안 함 |
| `auth/operation-not-allowed` | 4단계에서 익명/이메일 로그인 사용 설정 안 함 |
| 투표 시 `permission_denied` | 규칙 미게시(7단계), 또는 `databaseURL`이 다른 DB를 가리킴 |
| 관리자 단계 변경 시 `permission_denied` | 6단계 `admins/<UID>: true` 누락, 또는 UID 오타 |
| QR이 엉뚱한 주소를 가리킴 | QR은 열려 있는 주소 기준으로 만들어짐. 배포 주소에서 열면 자동으로 맞음 |
| 배포 후 404 | Pages 설정의 Branch가 `main`인지, 파일명이 `index.html`인지 확인 |

---

## 이 예제에서 배울 포인트
1. **정적 호스팅**: 서버 없이 `index.html`만 올려도 공개 사이트가 된다 (GitHub Pages).
2. **해시 라우팅**: `#tv / #mobile / #admin`으로 한 파일에서 역할을 나눈다.
3. **QR은 현재 주소 기준**: 배포 주소가 바뀌어도 코드 수정이 필요 없다.
4. **실시간 동기화**: DB 값을 `on('value')`로 구독하면 모든 기기에 자동 반영된다.
5. **보안은 코드가 아니라 규칙으로**: 공개된 소스에 PIN을 넣으면 누구나 볼 수 있다. 대신 **로그인 + 규칙**으로 "누가 무엇을 쓸 수 있는지"를 서버 쪽(Firebase)에서 막는다.
