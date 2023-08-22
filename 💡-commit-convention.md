## 📌 Commit Convention

EX. `[feat] 제품 목록 아코디언 UI 구현`

- feat : 새 기능 추가
- fix : 버그, 코드 수정
- refactor : 리팩토링
- design : CSS 등 UI 디자인 변경하는 경우
- docs : 문서 수정 (README)
- rename : 코드 수정 없이 파일, 폴더 명을 수정하거나 옮기기만 할 때
- remove : 코드 수정 없이 파일 혹은 폴더를 제거할 때

  
## 📌 branch 구분

✅ **main** : **정식 배포용 branch**. dev에 이상 없으면 main으로 업데이트

✅ **dev** : **개발용 branch**

☑️ feat/{페이지이름} : 페이지 단위로 branch 생성

☑️ feat/etc : 페이지 이외 개발 내용 (globalStyle, api, elements 등)

☑️ QA : QA 수정사항

  
## ⚠️ 주의사항

**pull request 보낼 때 conflict 발생 시 로컬에서 해결하고 다시 PR 보낼 것**