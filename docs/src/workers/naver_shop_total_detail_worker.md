# NAVER_SHOP_TOTAL_DETAIL 빌드 및 실행

이 문서는 `src/workers/naver_shop_total_detail_worker.py`를 사용하는 현재 통합 데몬을 기준으로 한다. 워커 파일을 단독 실행하지 않고 `main.py`를 PyInstaller로 빌드한다.

현재 워커는 일반 Chrome을 PyAutoGUI로 조작한다. 캡차가 나오면 이미지를 바탕화면에 저장하고 두 번째 Chrome 탭의 ChatGPT 화면에 이미지와 질문을 전달한다. 예전 음성 캡차용 Whisper, Torch, PyAudioWPatch, ffmpeg와 Whisper 모델은 이 워커의 빌드 및 실행에 필요하지 않다.

## 1. 준비 사항

- Windows 10/11 64비트, Python 3.11 64비트, Google Chrome
- 잠기지 않은 로그인 상태의 Windows 데스크톱. 이 워커는 실제 화면, 키보드, 마우스 및 클립보드를 사용하므로 서비스의 Session 0이나 잠긴 화면에서 실행할 수 없다.
- Chrome에서 접근할 수 있고 이미지 업로드가 가능한 ChatGPT 화면. 실행에 사용하는 Windows 계정의 Chrome 프로필에서 필요한 로그인을 미리 완료한다.
- 데몬이 사용할 MariaDB 접속 정보와 `NAVER_SHOP_TOTAL_DETAIL` 작업 데이터

Chrome 창과 탭의 포커스, 화면 구성, 파일 저장 대화상자 및 ChatGPT 화면의 키보드 이동 순서에 따라 자동화 결과가 달라질 수 있다. 실행 중에는 해당 세션에서 키보드와 마우스를 사용하지 않는 것이 좋다. 이미지 저장 파일은 Windows에 설정된 바탕화면의 `test_test_test.png`이며 같은 이름의 파일이 덮어써질 수 있다.

## 2. 빌드 환경 준비

PowerShell에서 프로젝트 루트로 이동해 네이버 전용 가상환경을 만든다.

```powershell
cd E:\git\crawl-deamon
py -3.11 -m venv .venv-naver-shop
.\.venv-naver-shop\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install PyMySQL==1.2.0 python-dotenv==1.2.2 pyinstaller PyAutoGUI pyperclip PyGetWindow
```

기존 `requirements-naver-shop.txt`는 예전 음성 캡차용 패키지를 포함하므로 위 명령을 사용한다. 설치를 확인한다.

```powershell
python -c "import pymysql, dotenv, pyautogui, pyperclip, pygetwindow; print('NAVER 패키지 확인 완료')"
python -m PyInstaller --version
```

## 3. 네이버 데몬 EXE 빌드

아래 명령은 네이버 전용 빌드다. 기존 루트의 spec 파일을 덮어쓰지 않도록 생성되는 spec 파일은 `build\naver-shop-spec`에 둔다. 팬더 Worker와 Selenium은 포함하지 않으므로 이 EXE는 `PANDA_MESSAGE` 서비스용으로 사용할 수 없다.

```powershell
cd E:\git\crawl-deamon
.\.venv-naver-shop\Scripts\Activate.ps1
New-Item -ItemType Directory -Force .\build\naver-shop-spec | Out-Null

python -m PyInstaller `
  --noconfirm `
  --clean `
  --onedir `
  --console `
  --name crawl-deamon-naver-shop `
  --paths . `
  --specpath .\build\naver-shop-spec `
  --hidden-import src.workers.naver_shop_total_detail_worker `
  --exclude-module src.workers.panda_worker `
  --exclude-module selenium `
  --exclude-module undetected_chromedriver `
  --exclude-module whisper `
  --exclude-module torch `
  --exclude-module pyaudiowpatch `
  .\main.py
```

빌드 결과는 `dist\crawl-deamon-naver-shop\crawl-deamon-naver-shop.exe`다. `--onedir` 빌드이므로 EXE뿐 아니라 같은 폴더의 `_internal` 등 의존 파일을 함께 배포한다.

## 4. 실행 환경 설정

`dist\crawl-deamon-naver-shop\.env`를 만들고 실제 값을 입력한다. EXE는 현재 작업 폴더가 아니라 **EXE와 같은 폴더**의 `.env`를 읽는다. 비밀번호와 URL은 운영 환경에 맞게 설정하고 외부에 공유하지 않는다.

```dotenv
DB_HOST=서버주소
DB_PORT=3306
DB_NAME=DB명
DB_USER=계정
DB_PASSWORD=비밀번호
DB_CHARSET=utf8mb4
DB_CONNECT_TIMEOUT=10

DAEMON_SERVICE_CODE=NAVER_SHOP_TOTAL_DETAIL
# Chrome 두 번째 탭에 열 이미지 업로드 가능한 ChatGPT 페이지 URL
CHAT_GPT_ANSWER=https://사용할-ChatGPT-페이지-주소

# 순위 조회를 함께 처리할 때만 true로 변경
NAVER_SHOP_RANK_ENABLED=false
NAVER_SHOP_RANK_USER_SERVICE_ID=8
```

`CHAT_GPT_ANSWER`는 일반 수집 작업이 브라우저를 열 때 읽는 필수 값이다. URL이 유효하고 해당 Chrome 프로필에서 바로 사용할 수 있는지 확인한다. `SELENIUM_HEADLESS`는 네이버 워커에 적용되지 않는다.

## 5. 실행 및 확인

```powershell
cd E:\git\crawl-deamon\dist\crawl-deamon-naver-shop
.\crawl-deamon-naver-shop.exe
```

시작 로그에서 담당 서비스 코드, DB 연결 상태, `[RANK] 사용=... | USER_SERVICE_ID=...`를 확인한다. READY 작업이 없으면 대기하며 재조회한다. 로그는 EXE 폴더의 `logs`에 저장된다.

실제 수집 작업에서 Chrome 첫 번째 탭의 네이버 페이지와 두 번째 탭의 ChatGPT 페이지가 열리는지, 결과가 DB에 저장되는지 확인한다. 캡차 발생 시 이미지 저장·업로드와 답변 복사 과정도 실제 화면에서 확인한다. 창 포커스나 ChatGPT UI가 바뀌면 해당 자동화가 실패할 수 있다.

작업 설정은 DB의 실행 설정에서 전달된다. 주요 항목은 `keyword`(쉼표로 구분 가능), `start_page`, `end_page`, `site_total_cnt`, `cpcha_cnt`, `dup_yn`이다. 전체 방문자 수가 0인 스토어는 건너뛰고, 0보다 크면서 `site_total_cnt` 이하인 결과를 저장한다. `site_total_cnt` 기본값은 0이므로 결과를 저장하려면 작업에 적절한 기준을 설정해야 한다. `dup_yn`을 켜면 같은 사용자 서비스의 기존 성공 결과에 있는 스토어명도 중복 제거에 사용한다. 데몬에서는 자동 Excel 저장을 사용하지 않는다.

## 6. 선택 사항: 쇼핑 순위 조회

순위 작업을 함께 처리하려면 `.env`의 `NAVER_SHOP_RANK_ENABLED=true`로 설정하고 해당 순위 요청의 `USER_SERVICE_ID`를 `NAVER_SHOP_RANK_USER_SERVICE_ID`에 지정한다. 기본값은 `8`이다. DB에 `SERVICE_EXECUTION_RANK_ITEM`과 관련 실행 이력 및 순위 요청 데이터가 준비되어 있어야 한다.

활성화하면 일반 작업이 없을 때와 네이버 수집 중 일부 처리 지점에서 순위 요청을 한 건씩 처리한다. 검색 결과는 최대 10페이지, 페이지당 40개를 확인하고 MID를 찾지 못하면 `OVER_400`으로 저장한다. 실행 결과는 순위 상세와 실행 이력에 기록된다.

현재 순위 단독 조회 경로는 ChatGPT 두 번째 탭을 직접 열지 않는다. 따라서 대기 중 순위 조회에서 캡차가 발생하는 경우 이미지 캡차 처리에 필요한 탭이 준비되지 않을 수 있다. 순위 기능을 켜기 전에 실제 환경에서 캡차 발생 시 동작을 확인한다.

## 7. 배포

다른 PC에는 `dist\crawl-deamon-naver-shop\` 폴더 전체와 해당 PC용 `.env`를 배치한다. 대상 PC에도 Chrome, 로그인된 Windows 데스크톱 및 사용할 ChatGPT 페이지 접근 환경이 필요하다. Whisper 모델이나 ffmpeg를 별도로 복사할 필요는 없다.
