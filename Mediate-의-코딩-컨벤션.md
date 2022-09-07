해당 문서는 추후 고도화 예정입니다.

## Mediate 의 코딩 컨벤션

- Indentation 은 4 spaces 로 설정한다.
- 메소드 이름은 Camel case 를, 파일 이름은 Pascal case 를 사용한다.
- 조회 기능 네이밍 시 Service 에서는 get 이라는 접두어를, Repository 에서는 find 라는 접두어를 사용한다.
- 네이밍 시 지나치게 길지 않은 이상 단어를 그대로 사용한다.
- if 문 작성 시 중괄호와 줄바꿈은 생략하지 않는다.
- 한 줄에 쓸 수 있는 코드의 길이는 intelliJ 의 기본 설정에 맞춘다. (120 Columns)
- Swagger 관련 코드는 Annotation 으로 작성하여 문서화 관련 코드를 분리한다.
- 비즈니스 에러는 Enum 코드로 관리한다.