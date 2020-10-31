## 프로젝트 구조 
- pages: 최상단 컴포넌트 (Main, Test, Result.jsx) 
- containers: main, test, result 
- component: main, test, result 
 TestSelectionInput 폴더 - index.jsx, style.js

## 경로 
- Main: /
- Test: /test
- Result: /result/:name

## API

DB: type count
각 타입별로 count를 저장함

전체 테스트한 유저 수를 불러오는 api
-> 각 테이블의 count를 더하기 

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
   "EI": "E",
   "TF": "T",
   "JP": "J"
}
```

서버가 결과를 보내줌 + 성향 순위 1위부터 차례대로 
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
