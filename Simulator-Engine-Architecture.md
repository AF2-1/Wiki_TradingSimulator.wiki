# Overview
![image](https://user-images.githubusercontent.com/35058063/170153236-3563d48d-5f4d-4436-bdc3-42aa953dca16.png)
- **DB**에서 OHLCV 데이터 로딩. 
- **Config**는 User가 Rule(Key-Value)을 입력.
- **Engine**을 통해 Rule대로 "매수, 매도, 보유, 익절, 손절"하는 과정을 거치고 각 과정에서 Engine Log를 Log DB에 적재 (참고 : [TS Engine](https://github.com/AF2-1/TradingSimulator), [DB Schema](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/Engine-DB-Schema))

<div align="center"><br></div>       

## Depth 1
![image](https://user-images.githubusercontent.com/35058063/170153280-95b42709-7640-4453-b15c-67abcabd5d5d.png)
- **Ref** : [Architecture Repository](https://app.diagrams.net/#G1eltoVl90LJDsXUebBo6Gap0RHzWcmA31)
- **Simulator Part**
  - **Dataloader** : DB에 있는 데이터 형태에서 Engine에서 처리하기 수월한 형태로 preprocessing 작업 진행
  - **Trade** : 매수/매도 조건을 검토해서 '주문 여부'를 결정함
  - **Order** : '주문'하기로 결정된 주식을 대상으로 Rule에 따른 '주문 가격'을 전달함
  - **Agent** : '주문 가격'을 바탕으로 '체결 여부' 판단해 나가면서 account update 및 engine log stacking 진행

<div align="center"><br></div>

- **Flask+Celery 구조도 설명**

<div align="center"><br></div>

## Directory Structure
```
├── .git
├── analysis
│   ├── engine.py
│   ├── schema.json
│   ├── utils.py
│   ├── __init__.py
│   └── __pycache__
├── app
│   ├── app.py
│   ├── request.json
│   └── __pycache__
├── dataloader
│   ├── mongo_dataloader.py
│   ├── mongo_server.py
│   └── __pycache__
├── logs
│   ├── config.py
│   ├── handler.py
│   ├── logfiles
│   │   ├── agent.log
│   │   ├── all.log
│   │   └── trade.log
│   ├── logger.py
│   └── __pycache__
├── requirements
│   ├── requirements_220406.txt
│   ├── requirements_220412.txt
│   ├── requirements_220517.txt
│   └── TA_Lib-0.4.24-cp38-cp38-win_amd64.whl
├── simulator
│   ├── base
│   │   ├── agent.py
│   │   ├── config.py
│   │   ├── order.py
│   │   ├── trade.py
│   │   └── __pycache__
│   ├── cfg
│   │   ├── agent_config.json
│   │   ├── info_config.json
│   │   ├── order_config.json
│   │   └── trade_config.json
│   ├── engine.py
│   ├── utils.py
│   └── __pycache__
├── test
│   ├── analysis_test.py
│   ├── cal_logic_test.py
│   ├── es_test.py
│   └── https
│       └── portofolio_execute
│           ├── http-client.env.json
│           └── portofolio_execute.http
└── __pycache__
```

