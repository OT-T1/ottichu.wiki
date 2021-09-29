## Branch
### master
현재 서비스가 가능한 상태의 파일들.
반드시 전에 테스트를 통해 서비스되기에 문제가 없어야 한다.

### sprint
현재 스프린트 기간에 만든 기능들을 Merge하고 Test하는 공간. `backend` + `frontend` 브랜치를 병합한다.   
여기서 Merge conflict 및 `master`브랜치로 보내기 전 테스트를 거친다.

### backend
backend의 개발을 merge하는 공간

### frontend
frontend의 개발을 merge하는 공간

## Other Branch
#### feature/crawling
현재 crawling데이터들을 긁어오고 전처리 후, DB로 보내는 과정을 담은 기능들을 관리하는 브랜치

#### feature/~~~
기능을 나누는 브랜치. 로컬에서 관리 후, (backend or frontend)브랜치로 머지한다. 깃에 푸쉬할 필요가 없는 브랜치