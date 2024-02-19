# Rule
- 라이브러리 추가하면 바로 디스코드에 안내하기

# Code
- 코드 명명은 카멜 케이스(단어가 바뀌면 첫 글자는 대문자)
- 코드 명명은 꼭 가독성과 이해에 유리하게
  - boolean : is~ (ex : isAppear)

# Commit Message
> [커밋 유형] : 커밋 사항 요약 <br>
> - 구체적인 커밋 내용...

## Commit Type(대소문자 꼭 구분)
>- Feat : 새 기능 추가 및 변경
>- Refactor : 기존 코드 변경, 마이그레이션 (기능의 변화가 주가 되지 않는 경우)
>- Fix : 오류 수정
>- Style : css, Resource 등의 추가 및 수정
>- Docs : README.md, tsconfig 등의 수정

## 예시
> Feat : CardModal 기능 추가 <br>
> - 메뉴 온/오프 기능 추가
> - API에서 card 데이터 적용
> - 댓글 작성 기능 추가

# Branch
- 항상 dev 브랜치에서 ```git checkout -b (브랜치명)```으로 브랜치 생성할 것
- 브랜치명은 feature/(깃허브아이디)/(담당 기능)# 
  - ex) ```git checkout -b feature/00TaciTa00/MainPage```

# PR
- **PR 올리면 가능하면 1시간 내로 다들 리뷰하기**
- 리뷰 하면 꼭 approve나 request 둘 중 하나 선택하기
