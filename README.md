# 12장 Node.js 실습

지능사물인터넷 12장 실습 저장소입니다.
Node.js를 설치하고, NPM으로 패키지를 설치한 뒤, Parcel로 "Hello world" 웹페이지를 개발 서버에 띄우고 배포용 파일로 build 합니다. 마지막으로 이 프로젝트를 Git으로 GitHub에 올립니다.

- 실습 환경: Mac, VS Code, zsh 터미널
- Node.js 20.17.0 (nvm으로 설치), npm 10.8.2

## 1. 실습 소개

| 도구 | 한 줄 설명 | 이 실습에서 쓰는 곳 |
|---|---|---|
| Node.js | JavaScript를 브라우저가 아닌 일반 컴퓨터에서 실행해 주는 runtime(실행 환경) | npm과 Parcel이 돌아가는 바탕 |
| NVM | node version manager. Node.js를 설치하고 버전을 골라 쓰게 해 주는 도구 | `nvm install 20.17.0`, `nvm use 20.17.0` |
| NPM | node package manager. 다른 개발자들이 만든 패키지를 설치하고 관리 | `npm init -y`, `npm install`, `npm run dev` |
| Parcel (parcel-bundler) | index.html과 필요한 패키지를 묶어 개발 서버를 띄우거나(dev), 배포용 파일을 만들어 줌(build) | 개발용 의존성(devDependencies) |
| lodash | 문자열·배열 등을 다루는 함수 모음 패키지. `_`라는 이름으로 불러 씀 | `_.camelCase("Hello world")` → `helloWorld` |
| Git / GitHub | Git은 소스를 중간중간 저장하고 기록하는 도구, GitHub는 그 소스를 올려 두는 서버 | `git add`, `git commit`, `git push` |

## 2. 폴더와 파일

```
nodes/
├── .gitignore          GitHub에 올리지 않을 폴더·파일 목록
├── index.html          웹페이지 뼈대. <head>에서 main.js를 불러옴
├── main.js             lodash를 불러와 콘솔에 Hello world, helloWorld 출력
├── package.json        프로젝트 정보, scripts(dev, build), 의존성 목록
├── package-lock.json   실제로 설치된 모든 패키지의 정확한 버전 목록
└── README.md           이 설명서
```

아래 폴더는 명령을 실행하면 자동으로 생깁니다. `.gitignore`에 적혀 있어서 GitHub에는 올라가지 않습니다.

| 폴더 | 언제 생기나 | 다시 만드는 법 |
|---|---|---|
| `node_modules/` | `npm install` (`npm i`) | `npm i` |
| `.cache/` | `npm run dev`, `npm run build` (Parcel 임시 파일) | 실행하면 자동으로 생김 |
| `dist/` | `npm run build` (개발 서버도 여기에 파일을 씀) | `npm run build` |

## 3. 실행 방법 (Mac 터미널)

nvm이 이미 설치되어 있다고 가정합니다. 아직 없으면 아래 "4. 단계별 실습 순서"의 1단계부터 하세요.

```bash
# 1) 저장소 내려받기
git clone https://github.com/tigerjs573-hub/nodes.git
cd nodes

# 2) 강의와 같은 Node.js 버전 사용
nvm install 20.17.0   # 처음 한 번만
nvm use 20.17.0
node -v               # v20.17.0

# 3) package.json에 적힌 패키지 설치 (node_modules 폴더가 생김)
npm i

# 4) 개발 서버 실행 → 브라우저에서 http://localhost:1234 접속
npm run dev
#    결과는 웹 화면이 아니라 개발자 도구 Console 탭에서 확인 (Chrome: Cmd+Option+I)
#    끝낼 때는 터미널에서 Ctrl+C

# 5) 배포용 파일 만들기 (dist 폴더가 생김)
npm run build
```

## 4. 단계별 실습 순서

이 저장소의 실습 결과는 처음에 한 번에 커밋했습니다(커밋 메시지 "프로젝트 생성"). 그래서 아래 2~8단계의 결과는 모두 그 커밋 안에 들어 있습니다.
직접 따라 할 때는 **빈 폴더를 새로 만들어** 아래 순서대로 진행하고, 단계가 끝날 때마다 이 저장소의 파일과 비교해 보세요.

커밋 기록 (아래 표는 오래된 것부터 적었습니다. `git log --oneline`으로 보면 반대로 가장 최근 커밋이 맨 위에 나옵니다):

| 커밋 메시지 | 내용 |
|---|---|
| 프로젝트 생성 | 2~8단계 실습 결과 전체 (.gitignore, index.html, main.js, package.json, package-lock.json) |
| Create iot-hw1 | GitHub 웹에서 실수로 만든 빈 파일 (실습과 무관) |
| 실수로 만든 빈 파일 iot-hw1 삭제 | 위 빈 파일 삭제 |
| .gitignore에 Mac·편집기·비밀값 파일 제외 항목 추가 | .DS_Store, .vscode/, .env 등 제외 항목 추가 |
| 12장 실습 설명 README 추가 | 이 README |
| README 설명 바로잡기와 dist 파일 열기 안내 추가 | 커밋 표 순서 설명, npm ls 출력 예시 수정, dist/index.html을 파일로 열 때 주의점 추가 (실습 코드는 그대로) |

### 1단계. NVM 설치와 Node.js 설치 (컴퓨터 설정, 커밋 없음)

강의자료는 Windows용 nvm-windows를 쓰지만, Mac에서는 Homebrew로 nvm을 설치합니다.

```bash
brew install nvm
mkdir -p ~/.nvm
```

`~/.zshrc` 파일 끝에 아래 세 줄을 넣고 터미널을 새로 엽니다(또는 `source ~/.zshrc`).

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"
```

```bash
nvm --version         # nvm 설치 확인 (Mac의 nvm은 0.40.x 같은 번호가 나옴)
nvm install 20.17.0   # Node.js 20.17.0 설치
nvm ls                # 설치된 Node.js 버전 목록
nvm use 20.17.0       # 지금 터미널에서 20.17.0 사용
node -v               # v20.17.0
```

| 명령 | 뜻 |
|---|---|
| `nvm ls` | 설치되어 있는 Node.js 버전들 |
| `nvm install 20.17.0` | 20.17.0 버전 설치 |
| `nvm use 20.17.0` | 20.17.0 버전 사용 (설치된 버전만 고를 수 있음) |
| `nvm --help` | 명령어 안내 |

nvm의 기본 버전이 다른 버전으로 되어 있으면 새 터미널을 열 때마다 `nvm use 20.17.0`을 다시 하거나, `nvm alias default 20.17.0`으로 기본값을 바꿉니다.

### 2단계. npm init (커밋 "프로젝트 생성")

VS Code에서 빈 폴더를 열고, 메뉴 Terminal → New Terminal로 터미널을 연 뒤:

```bash
npm init -y
```

`package.json`이 생깁니다. `"main": "index.js",` 줄은 필요 없으므로 지웁니다. 이 실습은 index.js가 아니라 index.html에서 시작하기 때문입니다.

### 3단계. 패키지 설치 (커밋 "프로젝트 생성")

```bash
npm install parcel-bundler -D   # 개발할 때만 필요 → devDependencies
npm install lodash              # 실제 브라우저 코드에서 쓰임 → dependencies
```

- `node_modules/` 폴더가 생기고, parcel-bundler와 그에 필요한 다른 패키지들이 함께 설치됩니다.
- `package-lock.json`에는 설치된 모든 패키지 목록이 저장됩니다.
- `package.json`에는 우리가 직접 설치한 패키지만 적힙니다.

```json
"devDependencies": {
  "parcel-bundler": "^1.12.5"
},
"dependencies": {
  "lodash": "^4.17.20"
}
```

lodash 버전이 `^4.17.20`인 이유는 7단계에서 설명합니다.

`npm i`를 하면 "vulnerabilities" 경고가 나옵니다. parcel-bundler 1.x가 오래된 패키지라서 함께 설치되는 패키지들에 대한 경고이고, 내 컴퓨터에서 하는 실습에는 영향이 없습니다. `npm audit fix`를 실행하면 package-lock.json이 바뀌므로 실습 중에는 하지 않아도 됩니다.

### 4단계. Hello world (커밋 "프로젝트 생성")

1. `index.html`을 만들고 `!` 입력 후 Tab → HTML 기본 뼈대가 자동 완성됩니다.
2. `<head>` 안, `<title>` 바로 아래에 main.js를 불러오는 줄을 추가합니다.

   ```html
   <script src="./main.js"></script>
   ```

3. `main.js`를 만들고 한 줄을 씁니다.

   ```js
   console.log("Hello world");
   ```

4. package.json의 `"scripts"`를 다음처럼 바꿉니다. `"dev"`는 `parcel index.html`을 줄여 부르는 이름입니다.

   ```json
   "scripts": {
     "dev": "parcel index.html",
     "build": "parcel build index.html"
   },
   ```

5. 개발 서버를 실행합니다.

   ```bash
   npm run dev
   ```

브라우저에서 `http://localhost:1234`에 접속하고 개발자 도구 Console 탭을 보면 `Hello world`가 찍혀 있습니다. 웹 화면(body)은 비어 있으므로 하얀 화면이 정상입니다.

### 5단계. lodash 사용 (커밋 "프로젝트 생성")

main.js를 아래처럼 고칩니다(이 저장소의 최종 main.js). 저장하면 개발 서버가 자동으로 다시 빌드하므로 브라우저 콘솔에서 바로 확인할 수 있습니다.

```js
import _ from 'lodash';

console.log("Hello world");
console.log(_.camelCase("Hello world"));
```

- `import _ from 'lodash';` : lodash 패키지를 `_`라는 이름으로 불러옴
- `_.camelCase("Hello world")` : 문자열을 camelCase 형태(`helloWorld`)로 바꿈

### 6단계. build (커밋 "프로젝트 생성")

터미널에서 Ctrl+C로 개발 서버를 끈 뒤 실행합니다.

```bash
npm run build
```

`dist/` 폴더에 브라우저 실행용 index.html과 js 파일이 생깁니다. 이 파일들은 압축과 난독화를 거쳐서 사람이 읽기 어렵습니다. 코드를 고칠 때는 dist가 아니라 원본(index.html, main.js)을 고칩니다.

### 7단계. 버전 번호와 ^ (커밋 "프로젝트 생성"의 package.json, package-lock.json)

버전 `4.17.20`은 major.minor.patch 순서입니다.

| 자리 | 번호가 다르면 | 언제 올라가나 |
|---|---|---|
| major (4) | 서로 호환되지 않음 | |
| minor (17) | 호환됨 | 새 기능이 추가될 때 |
| patch (20) | 호환됨 | 버그·오타를 고칠 때 |

버전 앞에 `^`가 붙으면 **major 버전 안에서 가장 최신 버전으로 업데이트**를 허용합니다. `^4.17.20`이면 4.x.x 중 최신까지는 올라가지만 5.0.0으로는 올라가지 않습니다.

```bash
npm info lodash               # 최신 버전 확인 (dist-tags의 latest)
npm install lodash@4.17.20    # 4.17.20 버전으로 변경
npm update lodash             # ^ 범위 안에서 다시 최신 버전으로 (^가 없으면 업데이트 안 됨)
npm ls lodash --depth=0       # 지금 설치된 버전 확인
```

이 저장소는 위 순서를 실행한 뒤의 상태입니다.

- package.json: `"lodash": "^4.17.20"` → `npm install lodash@4.17.20`을 할 때 적힌 값
- package-lock.json과 node_modules: lodash **4.18.1** → `npm update lodash`로 `^4.17.20` 범위(4.x.x) 안의 최신 버전까지 올라간 결과
- 지금 쓰는 npm(7 이상)은 `npm update`를 해도 package.json의 숫자는 그대로 두고 package-lock.json만 바꿉니다. package.json의 숫자까지 바꾸려면 `npm update lodash --save`를 씁니다.

### 8단계. GitHub에 push (커밋 "프로젝트 생성")

1. `.gitignore`를 만들고 올리지 않을 폴더를 적습니다. 세 폴더 모두 명령 한 번으로 다시 만들 수 있으므로 올릴 필요가 없습니다.

   ```
   .cache/
   dist/
   node_modules/
   ```

2. GitHub에서 New → Repository name 입력 → Create repository → HTTPS 주소 복사
3. 프로젝트 폴더의 터미널에서:

   ```bash
   git init                                                        # 처음 한 번
   git remote add origin https://github.com/<아이디>/<저장소이름>.git   # 처음 한 번
   git status                    # 바뀐 파일, 추적하지 않는 파일 확인
   git add .                     # 모든 파일을 커밋 준비 상태로
   git commit -m "프로젝트 생성"    # 커밋 메시지와 함께 저장
   git log                       # 커밋 정보 확인 (안 해도 됨)
   git push origin main          # GitHub에 올리기
   ```

- `<아이디>`, `<저장소이름>` 자리에는 2번에서 복사한 실제 주소를 넣습니다(`<`, `>`는 쓰지 않음).
- 강의자료는 `master` 브랜치를 쓰지만 이 저장소는 `main` 브랜치입니다. `git branch`로 내 브랜치 이름을 확인하고 그 이름으로 push합니다.
- 이 저장소를 내려받은 사람은 `npm i` 한 번으로 node_modules를 다시 설치할 수 있습니다.
- Public 저장소는 누구나 내려받을 수 있습니다. 비공개로 바꾸려면 저장소의 Settings → Danger Zone에서 private으로 바꿉니다.

## 5. 실행 결과

Mac, Node.js v20.17.0, npm 10.8.2에서 실행한 결과입니다(2026년 11월 확인).

### npm run dev

```
> iot-practice@1.0.0 dev
> parcel index.html

Server running at http://localhost:1234
✨  Built in 871ms.
```

`http://localhost:1234`에 접속하면 index.html이 응답(200)으로 오고, 브라우저 개발자 도구 Console 탭에 다음 두 줄이 찍힙니다.

```
Hello world
helloWorld
```

### npm run build

```
> iot-practice@1.0.0 build
> parcel build index.html

✨  Built in 3.52s.

dist/main.b4c24fab.js.map    717.95 KB     28ms
dist/main.b4c24fab.js          93.1 KB    3.11s
dist/index.html                  221 B     12ms
```

build된 `dist/index.html`은 압축되어 한 줄로 바뀌고, main.js 대신 묶인 파일을 불러옵니다.

```html
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Document</title><script src="/main.b4c24fab.js"></script></head><body> </body></html>
```

`<script src="/main.b4c24fab.js">`처럼 경로가 `/`로 시작하므로, `dist/index.html`을 Finder에서 더블클릭해 파일로 열면 js 파일을 찾지 못해 콘솔에 Hello world가 나오지 않습니다. 브라우저 콘솔 확인은 `npm run dev`로 띄운 `http://localhost:1234`에서 합니다.

참고로 build된 js 파일을 Node.js로 직접 실행해도 브라우저 콘솔과 같은 결과가 나옵니다(파일 이름은 build 결과에 나온 이름을 씁니다).

```bash
node dist/main.b4c24fab.js
```

```
Hello world
helloWorld
```

### 버전 확인

```
$ npm info lodash dist-tags
{ latest: '4.18.1' }

$ npm ls lodash --depth=0
iot-practice@1.0.0 /Users/(내 계정)/…/nodes
└── lodash@4.18.1
```

`npm ls` 첫 줄의 프로젝트 이름 뒤에는 내 컴퓨터의 프로젝트 폴더 경로가 나옵니다.

이 저장소를 새 폴더에 clone한 뒤 `npm ci` → `npm run build`를 해서 똑같이 build 되는 것도 확인했습니다.

## 6. 강의자료와 다른 점

index.html, main.js, package.json의 scripts(dev, build)와 설치한 패키지는 강의자료와 같습니다. 다른 점은 다음과 같습니다.

| 항목 | 강의자료 | 이 저장소 | 이유 |
|---|---|---|---|
| 운영체제 | Windows (PowerShell, nvm-windows) | Mac (zsh, Homebrew로 설치한 nvm) | 실습 환경이 Mac이기 때문. `nvm --version` 번호도 다르게 나오고, 경로는 `dist\` 대신 `dist/`로 표시됨 |
| 프로젝트 이름 | `test` | `iot-practice` | package.json의 name을 직접 정함. 그래서 실행 첫 줄이 `> iot-practice@1.0.0 dev`로 나옴 |
| package.json의 description | 지워진 상태 | `"description": ""`이 남아 있음 | 빈 값이라 동작에는 영향 없음 |
| lodash 버전 | `^4.17.21` | package.json은 `^4.17.20`, 실제 설치는 4.18.1 | 7단계 버전 실습(`npm install lodash@4.17.20` → `npm update lodash`)을 한 결과. 지금 npm은 update를 해도 package.json 숫자를 바꾸지 않음. `npm info lodash`의 최신 버전도 4.17.21에서 4.18.1로 바뀌어 있음 |
| build 결과 | `main.27fcb00d.js` 92.81 KB | `main.b4c24fab.js` 93.1 KB | lodash 버전과 실행 환경이 달라서 파일 이름의 해시와 크기가 조금 다름 |
| .gitignore | `node_moduels/` (오타) | `node_modules/`로 바르게 씀 + 추가 항목 | 오타가 있으면 node_modules가 제외되지 않음. Mac이 만드는 .DS_Store, VS Code 설정(.vscode/), 비밀값 파일(.env), 파이썬 가상환경(.venv/, \_\_pycache\_\_/)도 올리지 않도록 추가 |
| 브랜치 | `master` | `main` | 요즘 Git과 GitHub의 기본 브랜치 이름이 main. 그래서 `git push origin main` |
| 명령어 표기 | `–y`, `–D`, `–m ‘프로젝트 생성’` (긴 대시, 둥근 따옴표) | `-y`, `-D`, `-m "프로젝트 생성"` | 긴 대시와 둥근 따옴표는 터미널에서 제대로 동작하지 않음. 하이픈과 일반 따옴표로 입력해야 함 |
| nvm use 예시 | install은 20.17.0, use는 20.1.0 | install, use 모두 20.17.0 | use는 설치된 버전에만 쓸 수 있으므로 설치한 20.17.0을 사용 |
