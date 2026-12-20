---
title: "교육용 흉부 X-ray 판독 연습 PACS (팀 프로젝트)"
description: "정답을 가린 채 판독하고 제출하면 자동 채점되는 웹 PACS를 4명이 함께 만들었습니다. Firebase·상태 전이·채점·판독 리포트와 Otsu를 맡았습니다."
date: 2026-12-01
period: "2026.12"
status: "완료"
---

## 활동 시기와 진행 상태

2026년 12월 · 초급프로젝트 Term Project (4인 팀, 2조) · 완료

## 프로젝트 소개

흉부 X-ray 케이스를 저장·검색·열람·처리하는 교육용 웹 PACS입니다. 실습생은 정답 박스가 가려진 영상을 보고 판단(정상/폐렴 의심)과 위치를 골라 제출하고, 제출 즉시 자동 채점을 받습니다. 판독 리포트에서는 내 판독 · AI 결과 · 정답을 한 영상 위에 겹쳐 비교합니다.

> 공개 데이터(RSNA Pneumonia Detection)를 기반으로 한 교육용 모의 사례이며, 실제 진단이 아닙니다.

**주요 기능**

- 실습생 / 지도자 두 역할 로그인과 역할별 화면
- 지도자: 케이스 등록, 실습생 배정, 정답 입력, 피드백
- 실습생: 판독 → 제출 → 자동 채점 → 판독 리포트에서 3자 겹쳐 비교
- 영상 처리 4가지(CLAHE, Median, Otsu, Canny)와 ROI 분석
- AI 폐렴 음영 검출 결과를 참고로 표시 (YOLOv8)

**사용 기술**: Python 3.12, Streamlit, Firebase Authentication, Cloud Firestore, OpenCV, pydicom, pytest, JCloud 배포

## 본인 역할과 기여 범위

팀에서 B 역할(데이터·상태·채점·리포트)을 맡았습니다.

- **Firebase 설정과 DB 공통 모듈**: Firebase 프로젝트를 만들고 보안 규칙(`firestore.rules`)과 모든 화면이 함께 쓰는 DB 공통 틀(`pacs/db.py`)을 작성했습니다.
- **권한·상태 전이** (`pacs/status.py`): "누가, 어떤 상태에서" 할 수 있는지 검사합니다. 권한이 없으면 `PermissionDenied`, 지금 할 수 없는 단계면 `InvalidState`로 나눠 알려 줍니다.
- **자동 채점** (`pacs/grading.py`): 폐를 6구역으로 나누고, 실습생이 고른 구역과 정답 구역을 비교해 판단 정답·맞힌 구역·놓친 구역·과잉 표시를 계산합니다.
- **판독 리포트 화면(S-04)과 케이스 목록·배정 화면(S-06)**
- **Otsu 이진화**: 밝은 부분을 흰색으로 떼어 폐렴 음영 위치를 보여 주는 영상 처리와, 6장 비교 실험
- 모든 기능에 pytest 테스트를 함께 작성했습니다.

## 수행 과정과 선택 이유

- **역할·상태를 표 하나로 관리**: 배정 → 제출 → 피드백 같은 상태 변화를 표(8가지 전이)로 정리하고, 모든 데이터 함수가 이 표로 먼저 검사하게 했습니다. 화면마다 따로 검사하면 빠지는 곳이 생기기 때문입니다.
- **채점을 구역 단위로**: 박스 좌표를 그대로 비교하면 실습생이 정답과 몇 픽셀만 달라도 틀리게 됩니다. 교육용이라 "어느 쪽 폐의 어디쯤"을 맞혔는지가 중요해서 6구역으로 채점했습니다.
- **Otsu 선택**: 기준 밝기를 자동으로 정해 주어서, 실습생은 블러 하나만 조절하면 됩니다.
- **GitHub 협업**: Issue → 브랜치 → PR → 리뷰 → 병합 순서로 진행했고, main 브랜치는 승인 1개가 있어야 병합되게 막아 두었습니다.

## 산출물과 결과 설명

{{< tabs >}}
{{< tab label="Otsu 적용" src="/images/pacs-otsu.png" alt="판독 화면에서 원본과 Otsu 결과를 나란히 보기" >}}
{{< tab label="ROI 분석" src="/images/pacs-roi.png" alt="Otsu 결과 위에 ROI를 그려 평균과 히스토그램 확인" >}}
{{< tab label="비교 실험" src="/images/pacs-otsu-grid.png" alt="6장 영상의 원본과 blur 0, 3, 7 Otsu 결과 비교" >}}
{{< tab label="테스트" src="/images/pacs-pytest.png" alt="전체 pytest 576개 통과 화면" >}}
{{< /tabs >}}

- 전체 테스트 576개 통과
- Otsu 실험: 음영 ROI의 흰색 비율이 폐렴 3장 평균 89.3%, 정상 3장 평균 11.5%

**코드**: [github.com/jiwon051/team2-pacs-term-project](https://github.com/jiwon051/team2-pacs-term-project)

**실행 방법** (자세한 내용은 저장소 README)

```bash
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## 학습 결과와 개선 방향

- **배운 점**: 4명이 같은 저장소에서 일하려면 브랜치·PR·리뷰 규칙이 꼭 필요하다는 것을 느꼈습니다. 새 버전 파일을 커밋하지 않은 채 PR이 병합된 일이 있었는데, 그 뒤로는 커밋 후 항상 `git status`로 빠진 파일을 확인합니다.
- **어려웠던 점**: 권한·상태 규칙이 문서와 코드에서 똑같아야 해서, 문서가 바뀔 때마다 코드와 테스트를 함께 고쳐야 했습니다.
- **개선 방향**: Otsu는 영상 전체에 기준 하나를 써서 뼈·심장도 흰색이 됩니다. 구역마다 기준을 정하는 적응형 이진화를 시도해 보고 싶습니다.
