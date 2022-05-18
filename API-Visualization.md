# 1. Trading Simulation Flow
## Flow
 - **Screen Flow** : (1) TS Input -> (2) TS Loading -> (3) Save TS Result -> (4) Show Result
 - **API Flow** : Front -> Backend -> Engine -> Backend  / Engine -> Backend -> Front  
   - Ref : [API Flowchart](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/Engine-API-Flowchart)
## (1) TS Input
  - ![image](https://user-images.githubusercontent.com/35058063/168946314-4b4b58b0-c585-43f5-bf6b-5bb5f6fbd28e.png)
### Details
- 제한조건, 예외 등
## (2) TS Loading
  - ![image](https://user-images.githubusercontent.com/35058063/168951641-c1a32ba1-89a8-4ce5-90a6-74650cdd5291.png)
## (3) Save TS Result
  - ![image](https://user-images.githubusercontent.com/35058063/168951676-7643dbaa-ed8e-45f0-95fc-7b65b4135f0e.png)
## (4) Show Result
  - ![image](https://user-images.githubusercontent.com/35058063/168952232-cbf50bd3-eba6-4144-938a-ec0d9826d0da.png)
### 참고
  - ![image](https://user-images.githubusercontent.com/35058063/168954944-26e4a928-251a-4839-9b9d-9e0463faf69a.png)
    - 자산배분의 요약 부분은 팝업으로 결과 보여줌
    - 트레이딩에서 요약 부분은 **참고**의 내용 중 일부를 보여줄 예정이고 팝업으로 하거나 아니면 페이지로 하거나 선택 @dohyungkim

---------

<div align="center"><br></div>
<div align="center"><br></div>


# 2. Analysis of TS Result
## Flow
 - **Screen Flow** : (1) '자세히' Click -> (2) Tab Click -> (3) Show Tab Result 
 - **API Flow** : Front <-> Backend
   - Ref : [API Flowchart](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/Engine-API-Flowchart)
## Init page
  - ![image](https://user-images.githubusercontent.com/35058063/168951766-38673d08-4ed5-4ef7-a75b-4fec074a3eb9.png)
## (1) Tab1 : 입력 정보
  - ![image](https://user-images.githubusercontent.com/35058063/168953581-4a7b8b81-7572-420c-933b-207d23e77493.png)
  - ![image](https://user-images.githubusercontent.com/35058063/168953800-78351802-415b-4ada-8b05-69a38a21ce3b.png)
    - 변경 불가한 상태로

## (2) Tab2 : 매매 수익률 분석 (allate)
   - ![image](https://user-images.githubusercontent.com/35058063/168952370-86ea169d-939e-471e-bdec-8ea5a8b821ef.png)
   - ![image](https://user-images.githubusercontent.com/35058063/168953691-c4334334-0c8a-41bd-8c86-c9ea6006ef72.png)
   - ![image](https://user-images.githubusercontent.com/35058063/168953719-1941bf36-2bdf-4284-9558-574a22f56e4d.png)

## (3) Tab3 : 매매 통계 분석
  - ![image](https://user-images.githubusercontent.com/35058063/168953530-74384c05-5eb3-46bc-b984-fb10db21c448.png)

## (4) Tab4 : 거래내역
  -  ![image](https://user-images.githubusercontent.com/35058063/168953266-f738b480-6273-4cc1-b932-c74284d9626e.png)

---------

<div align="center"><br></div>
<div align="center"><br></div>

# 3. Screener (예정)