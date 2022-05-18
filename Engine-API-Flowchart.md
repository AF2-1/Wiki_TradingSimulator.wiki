# API Flowchart List
## portfolio_execute 
- URI : api/v1/simulator/{portfolio_id}/execution
- API Flow : Backend -> Engine, Engine->Backend, Engine->Backend, Backend->Engine
## portfolio_config
- URI : api/v1/simulator/{portfolio_id}/config
- API Flow : Front -> Backend 
   - Backend <-> DB(E), Backend -> Front
   - Backend <-> Engine <-> DB(E)
   - Backend <-> DB(B)

