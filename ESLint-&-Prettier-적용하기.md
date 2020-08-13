ESLint - 문법 검사 도구
Prettier - 코드 스타일 자동 정리 도구

1. VS Code 마켓플레이스에서 ESLint 와 Prettier 설치.
2. Prettier 설치 후 'f1' 누르고 "format" 이라고 입력한 다음 'enter' 를 누르면 적용 가능
3. Prettier 는 스타일을 쉽게 커스터마이징 할 수 있다는 것인데 루트 디렉터리(src,public 디렉터리들이 위치한 곳)에서 .prettierrc 파일 생성 후 아래의 내용 입력.
`{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2
}
`
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2
}

4. 매번 귀찮으니깐 파일>기본설정>설정 메뉴에서 "format on save" 검색해서 체크.
