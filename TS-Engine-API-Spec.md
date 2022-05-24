# TS Engine API Part
- **simulator part**
- **analysis part**
- **tshistory part**

# 1. simulator
## [Deprecated] api/v1/simulator/{person_id} [GET]
: 사용자 정보 [[참고]](https://www.notion.so/api-v1-simulator-person_id-dc495468af5c41b3a4fe2792ab8509c5)
- request
```python
{}
```
- response
```python
{"status": 200, "person_id": <PERSON_ID>}
```

## [Deprecated] api/v1/simulator/{person_id}/portfolio [POST]
: 사용자가 새 포트폴리오를 생성 [[참고]](https://www.notion.so/api-v1-simulator-person_id-portfolio-c0e78dde82b5465a9b04a723cb3515bf)
- request
```python
{}
```
- response
```python
{"status" : 200}
```

## [Deprecated] api/v1/simulator/{person_id}/portfolios [GET]
: 사용자가 생성한 포트폴리오 리스트 [[참고]](https://www.notion.so/api-v1-simulator-person_id-portfolios-377d6039bc4944afb65efb8ff02190ae)
- request
```python
{}
```
- response 
```python
{"status": 200, "portfolio_ids": [<PROTFOLIO_ID>, <PROTFOLIO_ID> ...]}
```

## (4) api/v1/simulator/{portfolio_id}/config [GET]
: [PORTFOLIO_ID]에 해당하는 initial parameter 내용 전체 [[참고]](https://www.notion.so/api-v1-simulator-portfolio_id-config-e1f93db416d54b72a123b2e42da4c77e)
- request
```python
{}
```
- response 
```python
{ 
   "agent":{"fee":0.00015,"slippage":0,"initBalance":50000000,"oneStockWeight":0.1,"maxHoldNum":10},
   "info":{"periods":["20200504","20200630"],"universe":"KOSPI"},
   "order":{
      "buyOrder":{"lookback":-1,"ptype":"CLOSE","tune":-0.00},
      "sellOrder":{"lookback":-1,"ptype":"BUYING","tune":-0.00},
      "timeOrder":{"lookback":-1,"ptype":"CLOSE","tune":-0.02}
   },
   "trade":{
      "buy":{"conditions":[{"name":"A","factor":"RSI","upper":0.7,"lower":0.1},{"name":"B","factor":"BOP","upper":0.9,"lower":0.5}],"logic":"A|B"},
      "sell":{"conditions":[{"name":"A","factor":"BOP","upper":1.0,"lower":0.95}],"logic":"A","timeCuts":[1,3]},
      "priority":{"condition":"MOM_1W","order":"descending"}
   }
}
```


## (5) api/v1/simulator/{portfolio_id}/execution [POST]
: 시뮬레이션을 수행. 실행 시간이 오래(10초~2분) 걸리므로, celery를 활용하여 async하게 return. [[참고]](https://www.notion.so/api-v1-simulator-portfolio_id-execution-5deacbf6d1ae4bcd9a1947f6035e9ed0)
- request 
```python
{ 
   "agent":{"fee":0.00015,"slippage":0,"initBalance":50000000,"oneStockWeight":0.1,"maxHoldNum":10},
   "info":{"periods":["20200504","20200630"],"universe":"KOSPI"},
   "order":{
      "buyOrder":{"lookback":-1,"ptype":"CLOSE","tune":-0.00},
      "sellOrder":{"lookback":-1,"ptype":"BUYING","tune":-0.00},
      "timeOrder":{"lookback":-1,"ptype":"CLOSE","tune":-0.02}
   },
   "trade":{
      "buy":{"conditions":[{"name":"A","factor":"RSI","upper":0.7,"lower":0.1},{"name":"B","factor":"BOP","upper":0.9,"lower":0.5}],"logic":"A|B"},
      "sell":{"conditions":[{"name":"A","factor":"BOP","upper":1.0,"lower":0.95}],"logic":"A","timeCuts":[1,3]},
      "priority":{"condition":"MOM_1W","order":"descending"}
   }
}
```
- response 
```python 
{"status": 200, "result" : <URL>}
```


-------



# 2. analysis
## (1) api/v1/analysis/{portfolio_id}/result [GET]
: [PORTFOLIO_ID]에서 기간에 해당하는 자산 조회 [[참고]](https://www.notion.so/api-v1-analysis-portfolio_id-result-de4fe1e19fcf4c0da96c7eb72a2827cf)
- request
```python
{}
```
- response
```python
{}
```
## (2) api/v1/analysis/{portfolio_id}/result/summary [GET]
: simulation 통계에 해당하는 결과 값 조회 [[참고]](https://www.notion.so/api-v1-analysis-portfolio_id-result-summary-a6f2fb90ebd74c27b12ba0dc70f6342d)
- request
```python
{}
```
- response
```python
{}
```
## (3) api/v1/analysis/{portfolio_id}/account-info [GET]
: [PORTFOLIO_ID]에서 기간에 해당하는 자산 조회 [[참고]](https://www.notion.so/api-v1-analysis-portfolio_id-account-info-f8c97a74bd974c48873940d10a8117db)
- request
```python
{"sim_start": yyyy-mm-dd, "sim_end": yyyy-mm-dd}
```
- response
```python
{
   "_id":{"$oid":"6257c50fe8e5d28af8749757"},"timestamp":"2022-04-14 06:54:07.273085",
   "level":"INFO","loggerName":"simulator.base.agent","module":"agent","method":"set_account",
   "portfolio_id":"[INPUT THE VALUE FROM BACKEND SERVER]","person_id":1,
   "init_balance":50000000,"total_asset":50000000,"cash":50000000,"investments":{},
   "message":"{'portfolio_id': '[INPUT THE VALUE FROM BACKEND SERVER]', 'person_id': 1, 'init_balance': 50000000.0, 'total_asset': 50000000.0, 'cash': 50000000.0, 'investments': {}}"
}
```
## (4) api/v1/analysis/{portfolio_id}/result/orders [GET]
: 주문 실행에 대한 거래 내역 조회, request에 입력한 조건은 전부 and로 들어가며 입력값이 없을 시 모든 document 조회 [[참고]](https://www.notion.so/api-v1-analysis-portfolio_id-result-orders-100412b901364024b596aaf1c657afec)
- request
```python
{”order_id”: INT, “timestamp”: yyyy-mm-dd, “method”: STRING, “tactics”: STRING, “ticker”: CHAR}
```
- response
```python
{}
```