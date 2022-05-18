# SPEC
- ip(host) : `192.168.153.49`
- port : `27017`
- database : `tmaxrobo`
- password  : `tmaxrobo1234`
- DB Instances
  > ![image](https://user-images.githubusercontent.com/35058063/168961742-906473e9-0d64-4e10-9805-a85b9a6101f7.png)
  - TradingSimulator에서 사용하는 Collection은 simulator & ts_history
- Data Size
  > ![image](https://user-images.githubusercontent.com/35058063/168961904-304b1da7-cb9a-4746-911e-9b0b86ebbe23.png)

# Schema
## simulator collections
- ![image](https://user-images.githubusercontent.com/35058063/168962885-eacb5e20-0f8d-4a43-afad-eb963b8fa865.png) 
- ![image](https://user-images.githubusercontent.com/35058063/168963132-ece6df96-468a-47de-adfa-93951dda1f73.png)
  - Collections : KOSPI, KOSDAQ, ETF_KR, TOTAL, Financial_Statement, Financial_TS
### Collection : KOSPI, KOSDAQ, ETF_KR, TOTAL
- ![image](https://user-images.githubusercontent.com/35058063/168963008-c29e096a-e6b7-4f84-81ce-f5ca04fe6f4b.png)
### Collection : Financial_Statement
- ![image](https://user-images.githubusercontent.com/35058063/168963646-f3b09088-caad-4ff2-a5a7-1695cf5ad59f.png)
  - info : [info details](https://www.notion.so/info-128c314cf4ea479f909b55b3c41c9a29)
### Collection : Financial_TS
## ts_history collections
- ![image](https://user-images.githubusercontent.com/35058063/168962798-b2835aae-c55b-4b7b-8e4f-f864cb28683c.png)
  - Collections : customer, order_tx, accounting_per_day, portfolio 
### Collection : customer, order_tx, accounting_per_day, portfolio  공통 부분
- ![image](https://user-images.githubusercontent.com/35058063/168963859-1dc9d288-1e0c-411f-b82e-64836ce2d811.png)




