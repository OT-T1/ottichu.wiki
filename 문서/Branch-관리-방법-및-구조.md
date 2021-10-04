## Branch
### master
현재 서비스가 가능한 상태의 파일들.
반드시 전에 테스트를 통해 서비스되기에 문제가 없어야 한다.

### sprint
현재 스프린트 기간에 만든 기능들을 Merge하고 Test하는 공간. `backend` + `frontend` 브랜치를 병합한다.   
여기서 Merge conflict 및 `master`브랜치로 보내기 전 테스트를 거친다.

### Branch by Part
```
각 파트의 브랜치 내에 파트명에 해당하는 디렉토리를 생성하고, 그 안에 해당 파트의 개발 소스를 위치시킨다.
(sprint나 master 병합 시 충돌 가능성이 있으므로...)
```
### backend
backend의 개발을 merge하는 브랜치

### frontend
frontend의 개발을 merge하는 브랜치  

frontend  
|---src  
　　|--- api: api관련 기능 개발을 위한 디렉토리  
　　|--- components: 컴포넌트 개발을 위한 디렉토리  
　　|　　|--- common: 공통으로 사용하는 컴포넌트 디렉토리  
　　|　　|--- main: 메인 페이지에서 사용하는 컴포넌트 디렉토리  
　　|　　|--- survey: 조사 페이지에서 사용하는 컴포넌트 디렉토리  
　　|　　|--- result: 결과 페이지에서 사용하는 컴포넌트 디렉토리  
　　|--- constants: 상수를 정의하는 디렉토리(요건 별도로 상수 파일로 만들어도 될 것 같음)  
　　|--- store: Redux관련 기능 개발을 위한 디렉토리  
　　|　　|--- modules: Action, ActionCreator, Reducer, Selector, Middleware 등을 개발하는 디렉토리  
　　|--- utils: Utility 함수 등을 개발하는 디렉토리

### data
데이터 처리 및 DB에 보내는 과정을 담는 브랜치  

data  
|---feature: 기능관련 코드들을 위한 디렉토리  
|　　|--analysis: 데이터 분석  
|　　|--crawling: 크롤링  
|--data: 분석 및 결과 데이터들을 위한 디렉토리  
　　|--analysis: 데이터 분석 및 결과 데이터  
　　|--crawling: 크롤러로 수집한 데이터셋  


## Other Branch

#### feature/#{이슈 번호}
기능을 나누는 브랜치. 로컬에서 관리 후, (backend or frontend)브랜치로 머지한다. 깃에 푸쉬할 필요가 없는 브랜치