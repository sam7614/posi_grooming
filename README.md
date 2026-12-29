# 긍정강화그루밍 학습기록

학생이 관찰과 판단을 기록하고 교수자가 Google Sheets에서 확인하는 수업용 웹앱입니다.

## 구성

- `index.html`: 수업 안내와 개인 연습 화면
- `learn.html`: 학생 배포용 접속 페이지와 카카오톡 미리보기
- `config.js`: 기존 Google Apps Script 웹앱 접속 주소
- `assets/`: 공유 페이지 대표 이미지
- `apps-script/Code.gs`: 로그인 확인, 기록 저장, 수정이력과 교수자 메뉴
- `apps-script/Index.html`: Apps Script에서 제공하는 학생 기록 입력 화면
- `setup.html`: 교수자 연결 안내
- `scripts/build.mjs`: 배포할 공개 파일만 dist에 복사

## 실행과 배포

Node.js 20 이상에서 `npm run build`를 실행합니다. 외부 패키지 설치 없이 빌드할 수 있습니다.

Vercel에서 이 저장소를 가져와 Framework Preset을 Other로 선택하고 Build Command를 `npm run build`, Output Directory를 `dist`로 설정합니다. 학생에게는 배포 주소의 `/learn` 페이지를 전달합니다. GitHub Pages의 기존 주소도 유지됩니다.

Vercel은 학생용 공개 페이지를 제공합니다. 로그인과 기록 저장은 기존 Google Apps Script 웹앱에서 처리되며, 학생은 접속 페이지의 학습기록 앱 열기를 누르면 이동합니다. Apps Script의 Code.gs를 Vercel 서버 함수로 실행하는 구조는 아닙니다.

Apps Script 코드를 변경했다면 해당 구글시트의 연결된 Apps Script 프로젝트에도 반영하고 배포 버전을 갱신해야 합니다. GitHub나 Vercel 배포만으로 Apps Script 실행 코드가 자동 갱신되지는 않습니다.

## 데이터 관리

학생별 아이디·패스워드 배부명단, 실제 학생 기록, 구글 인증정보와 컨설팅 자료는 저장소에 포함하지 않습니다. 교수자 구글시트의 공유 권한은 기존 설정을 유지합니다.
