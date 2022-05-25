# API Flow
## Case 1
![image](https://user-images.githubusercontent.com/35058063/170152641-db916c2a-1c1d-4066-bc86-0603b4458d0d.png)
- **특징**
  - 프론트에서 Polling 필요성 없어짐 : 트래픽 감소
  - 엔진에서도 연산 완료 후 바로 응답
  - 단, 백엔드에선 엔진 응답받기 전까지 non-block 상태 유지해야 효율적
- [APIs](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/TS-Engine-API-Spec)
  - api/v1/simulator/{portfolio_id}/config [GET]
  - api/v1/analysis/{portfolio_id}/result [GET]
  - api/v1/analysis/{portfolio_id}/result/summary [GET]
  - api/v1/analysis/{portfolio_id}/account-info [GET]
  - api/v1/analysis/{portfolio_id}/result/orders [GET]
## Case 2
![image](https://user-images.githubusercontent.com/35058063/170152660-748f598e-47cb-4451-b99b-58e1d9087975.png)
- **특징**
  - 프론트에선 완료 상태를 알기 위해 Polling 필요
  - 엔진에서는 추가적인 callback 통신 필요
- [APIs](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/TS-Engine-API-Spec)
  - api/v1/simulator/{portfolio_id}/execution [POST]



