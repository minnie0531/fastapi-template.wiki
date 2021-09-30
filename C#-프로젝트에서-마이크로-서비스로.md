1. iaData-api - Oracle DB와 communication하여 적절한  query나  Data를 가져오는 application

기존 C#프로젝트에서 AnalysisDataService.cs 부분을 endpoint로 변경 *

 예를 들면 아래와 같이 api를 변경 할 수 있음.

 api/data/v1/masterQuery (GET POST PUT DELETE)

api/data/v1/stepPeriodQuery

api/data/v1/lotGroupQuery

그리고 현재 코드의 흐름은 아래와 같습니다.

AnalysisDataService → XXXQuery.cs → 공통 parameter 치환 → DB Access 순으로 진행 됨

DB Access 의 경우 sqlAlchemy를 이용하여 접속하였으며 쉽게 사용가능하도록 모듈화 되어 있습니다.(custom_oralce) 해당 모듈은 기본 기능만 제공하고 있기 때문에 공통적으로 사용되는 부분이 새로 필요 하다면 구현 하여 update 하면 됩니다.

변환시 DataService의 함수 하나를 선택하고, 연결된 XXXQeury.cs를 regex를 이용하여 python으로 변환 합니다.  현재 프로젝트에는 다중상속이 상당히 많이 있어서 연결된 파일 역시 같이 변환을 진행 합니다. 상속을 따라가다 보면 중복된 상속 객체를 만나게 되는데 이 부분이 공통적으로 사용되는 파라미터에 대한 치환 및 값을 넣어 주는 부분 입니다. 이부분은 공통적으로 호출 할 수 있도록 class 를 정의 하고 외부 class에서 쉽게 이용 가능하도록 합니다. 

하나의 endpoint가 완성 되면 endpoint에대한 test 를 추가 합니다.

pytest를 이용하여 해당 endpoint 에 대한 동작을 확인 합니다.

 * 기본적으로 마이크로 서비스 개발시 API 에 대한 정의가 먼저 진행 되어야 합니다. API에 대한 정의는 명시적으로 어떤 서비스인지 어떤 기능을 제공하고 있는지에 대한 명세서 이기 때문에 프로젝트 시작 단계에서 진행되야 합니다.  - Garage 진행시는 분석 + 구현이 같이 진행되어서 순서가 섞여 있었지만, 실제 프로젝트를 진행할 때에는 분석 → API specification작성 → 구현 순으로 진행되는 것을 권장 합니다.

개인적으로 프로젝트를 진행하면서 변환 방법에 대해 설명 한 것으로 편리성이나 진행 방식이 매우 주관 적임을 알려 드립니다.

iaLogic-api - logic과 서비스를 모두 포함 Data 를 가져오면 해당 데이터를 가지고 로직을 돌려서 결과를 받아냄

 service 의 경우  iaData-api를 이용하여 데이터를 가져와서 logic에 해당하는 함수 호출




추가 기재
결과에 대한 endpoint
모듈화 테스트 gitlab link
fastapi template이용시 장점.
(동일한 형식의 로그 저장, 공통 formatter  linter사용, pre-commit git hook 사용으로 인한 코드 안정성 증가, api서버를 만들기 위한 기본피쳐 제공으로 start 허들이 낮음
공통적으로 사용되는 부분에 대해서 따로 관리 가능하고 get-started  프로젝트로 사용 가능) 

report 하기 위해서 sprint그리고 마지막  retrospective
jira 확인 정리 (sprint로 정의 하는 것도 괜찮을 듯)