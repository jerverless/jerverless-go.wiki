Jerverless v3.0 will be a complete golang re-write of jerverless Java version and also specially with following components.

### 1. Server Instance

This is responsible for converting http request data into stdin and stdout into http response data. server instance can be configured using `jerverless.yml`

### 2. Portal and Management GUI

This is a centralized area for managing and testing multiple serverless functions. Real-time monitoring can be done using WebSocket approach.

Some functionalities of this component are,

- Deploying new functions 
- Controlling, Testing and Monitoring each functions
- Dashboard 

### 3. CLI

Boilerplate code provider for many supported languages. Proposed commands are

- `jerverless create`
- `jerverless invoke`
- `jerverless deploy` 




