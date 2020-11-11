## 프로젝트 구조 
- pages: 최상단 컴포넌트 (Main, Test, Result.jsx) 
- containers: main, test, result 폴더
  - TestSelectionContainer.jsx
- component: main, test, result 폴더 
  - TestSelectionInput.jsx, TestTitle.jsx ... 

## 경로 
- Main: /
- Test: /test
- Result: /result/:name

## API

DB: type count
각 타입별로 count를 저장함

전체 테스트한 유저 수를 불러오는 api
-> 각 테이블의 count를 더하기 

DevQuestions/DesignerQuestions에서 질문지들을 받아오는 api
```
DevQuestions: [
   "dev1" : {  
     "question": "버스를 타고 가다가...",
     "E": "벨을 누른다",
     "I": "소심하게 그냥 앉아있는다"
    }
]
```

결과를 서버에 보내는 api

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
