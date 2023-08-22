## 🙋 MDD Members

| Name | Position | Link |  
| ---------- | ---------------- | -------------------------------- |  
| 조효은 | PO | |
| 손하영 | Designer | https://www.linkedin.com/in/hyeg/ |
| 김미리 | Frontend Developer | https://github.com/loveyoujgb |
| 배근아 | Frontend Developer | https://github.com/green9930 |
| 이태민 | Backend Developer | https://github.com/philomonx1 |

## 🛠️ 기술적 의사결정


<details>

<summary> <h2>🚨 coding convention</h2> </summary>

### 📌 folder / files

- 폴더 이름은 `camelCase`로 작성합니다.
- 파일 이름은 `PascalCase`로 작성합니다.
- 이미지 이름은 `snake_case`로 작성합니다.
- type은 types 폴더 내 member / disc / etc 파일로 구분하여 관리합니다.
    - memberTypes : 회원정보 관련 type
    - discTypes : 디스크 관련 type
    - etcTypes : 그 외 기타 type
    - 특정 컴포넌트 파일 내부에서만 쓰일 경우 편의성을 위해 컴포넌트 내부에 타입선언합니다.
- interface는 컴포넌트 파일 내 상단에 선언합니다.
    - 여러 파일에서 import하여 쓰일 경우 types 폴더 내 member / disc / etc 파일로 구분하여 관리합니다.
- max_length, max_size 등 제한사항은 utils 폴더 내 validations.ts 파일에서 관리합니다.
    
    ```tsx
    // example
    export const NICKNAME_MAX_LENGTH = 10;
    export const INTEREST_MAX_LENGTH = 10;
    export const INTRODUCE_MAX_LENGTH = 30;
    
    export const PASSWORD_MAX_LENGTH = 6;
    export const MEMBERNAME_MIN_LENGTH = 8;
    export const MEMBERNAME_MAX_LENGTH = 20;
    ```
    
### 📌 code

- 컴포넌트는 arrow function으로 작성합니다.
- 상수는 `SCREAMING_SNAKE_CASE`로 작성합니다.
- 함수명, 변수 이름은 `camelCase`로 작성합니다.
- (typescript) interface 선언은 `PascalCase`로 작성합니다.
- (typescript) type 선언은 `PascalCase`로 작성합니다.

### 📌 etc.

- 라이브러리 설치가 필요한 경우 팀원과 상의 후 결정합니다.
  
</details>

<details>

<summary> <h2>💡 commit convention</h2> </summary>

</details>
