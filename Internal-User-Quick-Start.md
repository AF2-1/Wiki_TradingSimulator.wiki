# Internal User Quick Start
> Engine 서버를 띄우거나 Engine을 Local에서 실행하고 싶은 유저
## Set Up Environment
- Engine SPEC : 
  - OS : Ubuntu 20.04.1 LTS
  - IP : ""
- python : requirements.txt (현재)
```
cd TradingSimulator/requirements
pip -r install requirements_220517.txt
pip install TA_Lib-0.4.24-cp38-cp38-win_amd64.whl #python bit 버전에 맞춰서 
```
- Docker file 작성 후 Docker hub (예정)
- PyPi 이용 pip에 register ; 추후 엔진연구원 작업 분업화를 위한 (예정)

## Quick Start
1. `python engine.py`
   - engine.py의 알고리즘 순서도 : [Simulator Engine Flowchart](https://github.com/AF2-1/Wiki_TradingSimulator/wiki/Simulator-Engine-Flowchart)