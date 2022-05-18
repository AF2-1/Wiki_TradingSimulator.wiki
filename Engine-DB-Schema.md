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

<div align="center"><br></div>

----

<div align="center"><br></div>

# Schema

## 1. simulator collections
> ![image](https://user-images.githubusercontent.com/35058063/168962885-eacb5e20-0f8d-4a43-afad-eb963b8fa865.png) 
>> ![image](https://user-images.githubusercontent.com/35058063/168963132-ece6df96-468a-47de-adfa-93951dda1f73.png)
  - Collections : KOSPI, KOSDAQ, ETF_KR, TOTAL, Financial_Statement, Financial_TS
### (1) Collection : KOSPI, KOSDAQ, ETF_KR, TOTAL
> ![image](https://user-images.githubusercontent.com/35058063/168963008-c29e096a-e6b7-4f84-81ce-f5ca04fe6f4b.png)
### (2) Collection : Financial_Statement
> ![image](https://user-images.githubusercontent.com/35058063/168963646-f3b09088-caad-4ff2-a5a7-1695cf5ad59f.png)
  - info : [info details](https://www.notion.so/info-128c314cf4ea479f909b55b3c41c9a29)
### (3) Collection : Financial_TS
> 예정


<div align="center"><br></div>

----

<div align="center"><br></div>


## 2. ts_history collections
> ![image](https://user-images.githubusercontent.com/35058063/168995682-e5795d2f-b6e3-4e80-b262-d9c082dfb788.png)
  - Collections : customer, order_tx, accounting_per_day, portfolio 
### (1) Collection : customer, order_tx, accounting_per_day, portfolio  공통 부분
> ![image](https://user-images.githubusercontent.com/35058063/168963859-1dc9d288-1e0c-411f-b82e-64836ce2d811.png)
### (2) Collection : customer
> ![image](https://user-images.githubusercontent.com/35058063/168994198-27ba35e8-12c9-4634-b8d1-ce1078dfc5b8.png)
### (3) Collection : portfolio
> ![image](https://user-images.githubusercontent.com/35058063/168994257-79b7c18d-a783-4011-ae6c-aacc6a7a194e.png)
### (4) Collection : accounting_per_day
> ![image](https://user-images.githubusercontent.com/35058063/168994347-94dd51c0-2569-4ad4-9e90-b624ed04e85a.png)
### (5) Collection : order_tx
> ![image](https://user-images.githubusercontent.com/35058063/168994413-b742984a-d8c6-4f19-ac22-ce0fd7bfbe7e.png)

