# 1. simulator
## [Deprecated] api/v1/simulator/{person_id} [GET]
: 사용자 정보
- response : {”status”: 200, “person_id”: <PERSON_ID>}

## [Deprecated] api/v1/simulator/{person_id}/portfolio [POST]
: 사용자가 새 포트폴리오를 생성
- response

## [Deprecated] api/v1/simulator/{person_id}/portfolios [GET]
: 사용자가 생성한 포트폴리오 리스트
- response : {”status”: 200, “portfolio_ids”: [<PROTFOLIO_ID>, <PROTFOLIO_ID> ...]}

## (4) api/v1/simulator/{portfolio_id}/config [GET]
: [PORTFOLIO_ID]에 해당하는 initial parameter 내용 전체
- response : [[EXAMPLE : api/v1/simulator/{portfolio_id}/config]](https://www.notion.so/execution-api-request-fd49ac6fbb4f4912bd7cd33215a983dd)

## (5) api/v1/simulator/{portfolio_id}/execution [POST]
- request : [[REQUEST : api/v1/simulator/{portfolio_id}/execution]](https://www.notion.so/execution-api-request-fd49ac6fbb4f4912bd7cd33215a983dd)
- response : {”status”: 200, "result" : <URL>}


-------



# 2. analysis
## (1) api/v1/analysis/{portfolio_id}/result [GET]
: [PORTFOLIO_ID]에서 기간에 해당하는 자산 조회
## (2) api/v1/analysis/{portfolio_id}/result/summary [GET]
: simulation 통계에 해당하는 결과 값 [[DETAILS : api/v1/analysis/{portfolio_id}/result/summary]](https://www.notion.so/api-v1-analysis-portfolio_id-result-summary-a6f2fb90ebd74c27b12ba0dc70f6342d)
## (3) api/v1/analysis/{portfolio_id}/account-info [GET]
: [PORTFOLIO_ID]에서 기간에 해당하는 자산 조회
## (4) api/v1/analysis/{portfolio_id}/result/orders [GET]
: 주문 실행에 대한 거래 내역 조회, request에 입력한 조건은 전부 and로 들어가며 입력값이 없을 시 모든 document 조회
- request :{”order_id”: INT,
 “timestamp”: yyyy-mm-dd,
 “method”: STRING,
 “tactics”: STRING,
 “ticker”: CHAR}