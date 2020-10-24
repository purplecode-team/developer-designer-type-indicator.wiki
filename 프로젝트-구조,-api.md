## 프로젝트 구조 
- pages: 최상단 컴포넌트 (Main, Test, Result.jsx) 
- containers: main, test, result 
- component: main, test, result 
 TestSelectionInput 폴더 - index.jsx, style.js

## 경로 
- Main: /
- Test: /test/:id 
  url을 입력해도 중간부터 테스트 불가능 
- Result: /result/:name

## API

type: EI || TF || JP

질문지들을 받아오는 api
```json
questions: [
   { 
     "id": 1,
     "type": "EI",
     "question": "blah blah"
    }
]
```

결과를 서버에 보내는 api
서버에서 계산하는게 힘들다면 프론트에서 타입을 보내줘도 ok
```json
data: {
   "EI": 3,
   "TF": 0,
   "JP": 1
}
```

서버가 결과를 보내줌 
```json
data: {
   "name": "다람쥐",
   "description": "다람쥐에 대한 설명",
   "rank": [
       {
          "id": 1,
          "name": "여우",
          "rate": 22
       }
    ]
}
```
