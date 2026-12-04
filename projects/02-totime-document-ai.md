# ToTime — 문서 기반 일정 추출 및 워크시트 자동화

> PNU × Upstage Document AI Challenge 2025 팀 프로젝트  
> 원본 저장소: [2024-PNU-SW-StudyGroup/DAIC-ToTime](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime)

## 1. 프로젝트 개요

ToTime은 PDF, PPT, 이미지 등 일정이 포함된 문서를 분석해 날짜·시간·마감일 정보를 추출하고, 이를 타임라인이나 업무 워크시트 형태로 정리하는 것을 목표로 한 문서 기반 일정 관리 서비스다.

프로젝트가 해결하고자 한 문제는 팀 프로젝트, 대학병원 회진, 조직 내 업무 등에서 일정이 문서 여러 곳에 흩어져 있어 사람이 직접 확인해야 하고, 그 과정에서 일정 누락이나 업무 중복이 발생할 수 있다는 점이다.

## 2. 목표 기능 및 서비스 흐름

팀 README에 기술된 목표 흐름은 다음과 같다.

1. 사용자가 PDF·PPT·이미지 등 문서를 업로드한다.
2. Upstage Document Parse API를 이용해 문서의 텍스트와 일정 관련 정보를 추출한다.
3. 문서 내용의 임베딩 및 중요도 분석을 통해 업무 우선순위를 판단하는 기능을 목표로 한다.
4. 사용자가 선택한 템플릿에 따라 워크시트를 구성한다.
5. 타임라인, 업무 리스트, 체크리스트 등의 형태로 결과를 제공한다.
6. Notion·Google Calendar 연동은 README에 소개되어 있으나, 현재 공개 코드에서 구현은 확인되지 않는다.

### README에 명시된 주요 기능

- PDF·PPT·이미지 문서 파싱
- 일정·시간·마감일 정보 추출
- 타임라인 시각화
- 업무 리스트·체크리스트·일정표 형태의 워크시트 생성
- Solar Embedding을 이용한 중요도/우선순위 분석 구상
- Notion·Google Calendar 연동 구상
- Differential Privacy 및 조직별 인트라넷 제공은 향후 계획으로 기재

## 3. 공개 소스 코드에서 확인되는 구현

현재 원본 저장소의 공개 트리는 `README.md`와 `app.py` 두 파일로 구성되어 있다. `app.py`에서 확인되는 구현은 다음과 같다.

### 문서 입력 및 파싱

- Streamlit의 다중 파일 업로드 UI 제공
- PDF, HWP, DOCX, PPTX 및 JPG/PNG 이미지 업로드 허용
- 환경 변수 `UPSTAGE_API_KEY`를 이용한 API 인증
- Upstage Document Parse API에 파일을 전송하고 text/markdown/html 출력 형식을 선택
- OCR 자동 옵션 및 split 단위(none/page/element) 선택

### 일정 데이터 추출

- 정규표현식으로 `YYYY-MM-DD`, `YYYY/MM/DD`, `MM/DD`, `MM-DD`, `N일` 형태의 날짜 패턴 검색
- 날짜가 포함된 줄을 기준으로 Task 제목을 구성
- dateutil parser로 날짜 변환 후 Start, Finish, Deadline 필드 생성

### 코드에서 확인되는 제약 및 미완성 범위

- 날짜 정규식에는 시간 표현을 추출하는 패턴이 없어, 현재 구현은 날짜 중심의 단순 추출이다. README의 '시간 데이터' 목표와 실제 구현 범위를 구분해야 한다.
- 연도가 생략된 날짜는 `datetime.today()`를 기본값으로 사용하므로, 실행 시점에 따라 해석 연도가 달라질 수 있다.
- `Finish`는 시작 시각에 1시간을 더한 뒤 날짜만 저장한다. 따라서 같은 날짜 안의 일정은 `Start`와 `Finish`가 동일한 날짜가 되어 타임라인에서 기간이 0일로 처리될 수 있다.
- 공개 저장소에서 확인되는 실행 파일은 `app.py`와 README이며, 의존성 목록 파일이나 테스트 코드는 확인되지 않았다.

이 항목들은 공개 코드의 정적 확인 결과이며, 실제 실행 환경에서의 동작 검증을 의미하지 않는다.

### 워크시트 시각화 및 내보내기

- Plotly 기반 타임라인(Gantt 형태)
- Streamlit 체크박스 기반 Checklist
- 3열 Kanban 형태의 간단한 보드
- 결과를 CSV와 Markdown 파일로 다운로드

### 구현 범위 해석 시 주의점

README에는 Solar Embedding 기반 중요도 분석이 소개되어 있지만, 현재 공개된 `app.py`에서는 임베딩 호출이나 중요도 점수 산출 코드를 확인할 수 없다. 또한 Notion·Google Calendar 연동, Differential Privacy도 공개 코드에서 구현이 확인되지 않으며, 일부는 README에서 계획 또는 로드맵으로 표현되어 있다.

따라서 포트폴리오에서는 README에 기술된 목표/설계와 공개 코드에서 확인되는 실제 구현을 구분한다.

## 4. 개인 역할 및 확인 가능한 기여

### 팀 내 역할

팀 README의 팀원 표에는 최지훈(`zihoonman`)의 역할이 **팀장 / 모델 개발**로 기재되어 있다.

### Git 기록으로 확인되는 직접 기여

원본 저장소의 커밋 기록에서 `zihoonman` 계정으로 작성된 커밋 11건을 확인했다. 확인된 커밋은 모두 `README.md` 수정이며, 2025년 5월 26일부터 5월 28일까지 작성되었다.

수정 내용에서 확인되는 기여는 다음과 같다.

- DocScheduler에서 ToTime으로 프로젝트 설명을 구체화
- 서비스 개요 및 문제 정의/기대 효과 작성
- 주요 기능을 문서 파싱, 타임라인, 워크시트, 중요도 분석, 외부 연동 등의 항목으로 정리
- Upstage Document Parse 및 Solar Embedding API의 활용 방향 설명
- 서비스 이용 시나리오 및 처리 단계 정리
- 임베딩 기반 중요도 분석에 대한 기술 구현 요약 작성
- 팀원 및 역할 정보 정리

대표 커밋:
- [프로젝트 설명 및 문제 정의 추가](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/commit/394a9fbe5f86258e2d63e1c33d02ae72660d2b50)
- [서비스 주요 기능 정리](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/commit/d271a91495050e5270b54ccd9d9b8b3fa2f0689a)
- [기술 구현 요약 추가](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/commit/f03e11ff19434610c9b83289dfd5de68a5eda94c)
- [최종 README 구조 정리](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/commit/a614e9084657bd6768957c16b6b4105eb4cd6e27)

### 코드 기여에 관한 한계

현재 공개된 `app.py`는 이서준(`Leeseojun035`) 계정의 커밋으로 추가된 것을 확인했다. 공개된 파일 및 커밋 기록만으로는 최지훈이 직접 작성한 모델 코드나 임베딩 구현 코드를 특정할 수 없다.

따라서 현재 문서에서는 팀 README에 기재된 담당 역할과 Git 기록으로 확인되는 직접 기여를 구분해 기술한다. 모델 개발 과정에서 실제로 작성한 코드, 실험, 설계 자료가 별도로 있다면 이를 확인한 뒤 개인 기여 항목에 추가할 수 있다.

## 5. 기술 스택

| 영역 | 기술 | 근거 및 범위 |
|---|---|---|
| UI | Streamlit | 공개 `app.py` 구현 |
| 문서 파싱 | Upstage Document Parse API | 공개 `app.py` API 호출 |
| 텍스트/날짜 처리 | Python, regex, python-dateutil | 공개 `app.py` 구현 |
| 데이터 처리 | pandas | 공개 `app.py` 구현 |
| 시각화 | Plotly | 공개 `app.py` 타임라인 |
| AI 임베딩 | Upstage Solar Embedding | README에 활용 방향 명시, 현재 공개 코드에서 구현 미확인 |
| 외부 서비스 연동 | Notion, Google Calendar | README의 기능 설명, 현재 공개 코드에서 구현 미확인 |

## 6. 프로젝트를 통해 다룬 주제

- 비정형 문서에서 일정 정보를 구조화하는 Document AI 문제
- OCR/문서 파싱 결과를 후처리해 업무 데이터로 전환하는 과정
- 추출된 일정 데이터를 다양한 워크시트 UI로 표현하는 방법
- 임베딩 기반 중요도 분석을 서비스에 연결하는 설계 방향
- 팀 프로젝트에서 문제 정의, 기능 명세, 기술 활용 방향을 문서화하는 과정

## 7. 참고 링크

- [원본 저장소](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime)
- [README](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/blob/main/README.md)
- [app.py](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/blob/main/app.py)
- [개인 계정 커밋 목록](https://github.com/2024-PNU-SW-StudyGroup/DAIC-ToTime/commits/main/?author=zihoonman)
