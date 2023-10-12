# 보안 규칙

- `.env` 파일 로컬에서 만들기 - 최상위 위치(gitignore와 같은 위치)
- gitignore에 `.env` 추가
- `.env`에 들어갈 내용 - 디코 코드 공유 방 참고

# 함수

- Arrow function

```tsx
const Component = ({}: Props) => {
	
}
```

```tsx
// good
const A = () => {}

// bad
const A = function A(){}
```

# event는 e로 쓰기

```jsx
const handleOnKeyPress = (e) =>
```

# Typescript 규칙

### **types.d.ts 파일 이용하기**

- **여러 컴포넌트에서 계속 쓰이는 type만 types.d.ts 파일에 선언해서 쓰기**
- **이렇게 선언한 type은 따로 import하지 않아도 여러 파일에서 쓸 수 있습니다.**
- **type보단 interface 쓰기**

```jsx
// TodoItem type
declare interface TodoItem {
  id: string;
  title: string;
  content: string;
  isDone: boolean;
}
```


## Naming

- 변수, 함수 : camelCase
- 상수 : SNAKE_CASE
- 페이지 폴더: 소문자
- 일반 폴더: PascalCase
- 컴포넌트: PascalCase

## Prettier

.prettierrc.json 파일 사용

```jsx
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "auto",
  "htmlWhitespaceSensitivity": "css",
  "jsxBracketSameLine": false,
  "jsxSingleQuote": false,
  "printWidth": 80,
  "proseWrap": "preserve",
  "quoteProps": "as-needed",
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "useTabs": false
}
```

# 코딩 스타일

- if문 사용

```tsx
// good
if(true) {
	return
}

// bad
if(true) return
```

- early return

```tsx
// good
if(!a) {
  console.log('not a')
  return
}

console.log('a')

// bad
if(a) {
  console.log('a')
} else {
  console.log('not a')
}
```


### ⭐ `<Section>`과 `<Article>` 외의 component 이름은 알아보기 쉽게 정하기!

[[section vs article [2/14]](https://velog.io/@garcon/section-vs-article-214)](https://velog.io/@garcon/section-vs-article-214)

# 기타

- 사용하지 않는 import는 지웁니다. (`option`+`shift`+`O`) /  (`alt`+`shift`+`O`)
- import React 지우기