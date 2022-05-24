# Overview

![image](https://user-images.githubusercontent.com/35058063/169934994-452fa6cb-0a10-4170-b166-42d9e5a4d544.png)
- **DB**에서 OHLCV 데이터 로딩. 
- **Config**는 User가 Rule(Key-Value)을 입력.
- **Engine**을 통해 Rule대로 "매수, 매도, 보유, 익절, 손절"하는 과정을 거치고 각 과정에서 Engine Log를 Log DB에 적재 (참고 : [TS Engine](https://github.com/AF2-1/TradingSimulator), [DB Schema](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/Engine-DB-Schema))
       

## Depth 1
![image](https://user-images.githubusercontent.com/35058063/169937292-5582adab-5005-44cd-a7e7-3e6434fbf626.png)
- **Ref** : [Architecture Repository](https://app.diagrams.net/#G1eltoVl90LJDsXUebBo6Gap0RHzWcmA31)
- **Simulator Part**
  - **Dataloader** : DB에 있는 데이터 형태에서 Engine에서 처리하기 수월한 형태로 preprocessing 작업 진행
  - **Trade** : 매수/매도 조건을 검토해서 '주문 여부'를 결정함
  - **Order** : '주문'하기로 결정된 주식을 대상으로 Rule에 따른 '주문 가격'을 전달함
  - **Agent** : '주문 가격'을 바탕으로 '체결 여부' 판단해 나가면서 account update 및 engine log stacking 진행

## 참고
### Directory Structure
![image](https://user-images.githubusercontent.com/35058063/169935188-faf63e58-eda0-4ecf-af6e-5121fbdd559b.png)

