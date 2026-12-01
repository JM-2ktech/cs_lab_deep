# Copilot 심화 과정 (3일)

Microsoft 365 Copilot과 Copilot Studio를 이미 써 본 사람을 위한 3일 핸즈온 교안입니다. 같은 Copilot이 앱과 실행 환경에 따라 다르게 일하는 것을 보고, 업무 규칙과 형식을 스킬·에이전트로 정해 두고, AI·시스템·사람 사이에 업무를 나눕니다.

배포: https://jm-2ktech.github.io/cs_lab_deep/

## 일차별 구성

하루 4시간입니다. 휴식 20분을 사이에 두고 전반과 후반으로 나눕니다.

| 일차 | 주제 | 하는 일 | 끝나면 남는 것 |
|---|---|---|---|
| [D1](docs/deep/day1.md) | 이해와 선정 | 실행 환경 · 개인 설정 · 앱마다 다른 Copilot · Excel과 Chat 비교 · 답을 원본으로 확인 · 내 업무에 맞는 환경 고르기 | 개인 설정, 규칙을 넣어 다시 물은 대화, 환경 선정 메모 |
| [D2](docs/deep/day2.md) | 확장과 자산화 | 코드 실행 공간 · 처리 방식 명시 · SQL 분석 · PowerPoint 사용자 지정 기술 · Chat 스킬 · 산출물 형식 고정 · OCR 리딩 에이전트 | 분석 결과 xlsx 2개, 스킬(가져온 것 · 만든 것 · 형식 고정 3개), 전표 판독 에이전트 |
| [D3](docs/deep/day3.md) | 위임과 통제 | 업무 나누기 · SharePoint List 설계와 만들기 · 표준 에이전트 · 에이전트 흐름으로 등록 · 승인 흐름 · 내 업무 구조 고르기 | 요청 List, 등록 에이전트, 승인 흐름 |

절별 시간은 각 일차 페이지 맨 위 「시간표」에 있습니다.

그 밖의 페이지

- [부록](docs/appendix/) — 채널 게시, 연결된 에이전트, 에이전트 내부 동작, 지침 마크다운, 모델 비교, 읽어 오는 양, Copilot Studio로 가져가기
- [Chat으로 이미지 만들기](docs/deep/appendix-image.md)
- [용어집](docs/glossary.md)

## 실습 파일

`assets/download/deep/`에 있습니다. 일차 페이지의 「준비」 절에서 링크로 받습니다.

| 일차 | 파일 |
|---|---|
| D1 | `화장품판매_50만행.xlsx`(대안 `화장품판매_30만행.xlsx`), `D1_채널별매출.xlsx`, `D1_판매보고서.docx`, `D1_판매실적발표.pptx` |
| D2 | `D2_실습파일.zip` 하나에 모두 들어 있음. 판매 데이터, 스킬 패키지(`*.zip`), 점검용 덱, 전표 PDF, OCR 지침, 거래처 목록 |
| D3 | `D3_판매이슈요청.xlsx` |

문서와 데이터는 모두 가상의 회사와 가상의 거래로 만든 것입니다.

## 준비물

- Microsoft 365 Copilot 라이선스가 있는 계정 (Chat, Excel · Word · PowerPoint의 Copilot, Agent Builder)
- 개인 OneDrive
- D3: SharePoint 사이트에서 List를 만들 권한, Copilot Studio와 Power Automate를 쓸 수 있는 환경

메뉴 노출과 파일 정책은 테넌트 설정에 따라 다를 수 있습니다. 교안의 측정값은 과정 준비 때의 측정이며, 응답 시간과 결과는 실행할 때마다 달라질 수 있습니다.

## 로컬에서 보기

```bash
bundle install
bundle exec jekyll serve
```

http://localhost:4000/cs_lab_deep/ 에서 확인합니다. 배포는 `main`에 푸시하면 GitHub Actions(`.github/workflows/pages.yml`)가 합니다.

## 폴더 구조

```
├── _config.yml                  Jekyll 설정 (baseurl: /cs_lab_deep)
├── index.md                     홈
├── docs/
│   ├── deep/day1.md ~ day3.md    D1~D3
│   ├── deep/appendix-image.md    Chat으로 이미지 만들기
│   ├── appendix/                 부록
│   └── glossary.md               용어집
└── assets/
    ├── deep/day1/ ~ day3/        스텝 스크린샷
    ├── download/deep/            실습 파일
    └── appendix/                 부록 스크린샷
```

입문 과정에서 가져온 자산 폴더(`assets/lab1/` ~ `lab6/`, `finale/`, `opening/`, `survey/`, `decks/`)가 남아 있습니다. 지금 페이지에서는 참조하지 않습니다.

## 저작 규칙

- 스텝 수 × 1.5분에 측정한 대기 시간과 설명 시간을 더해 절 시간을 셉니다. 시간이 남으면 내용을 더합니다.
- 화면 설명은 실제 화면에서 측정하고 찍은 것만 씁니다. 측정한 값은 「과정 준비 때 측정한 결과」로 적습니다.
- 본문은 중립 표기로 씁니다.
- 절 안의 번호 목록을 끊어 이어 쓸 때는 `{: start="N" }`을 붙입니다. 테마가 CSS 카운터로 번호를 그려 이것이 없으면 1부터 다시 찍힙니다.
