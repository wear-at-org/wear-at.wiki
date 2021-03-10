## endpoint
- local: http://localhost:8089/v1
- dev:
- production:

## cookie
- token: 
  - type: string
  - httponly
- user:
  - type: url encoded json string
```
{
  "id": {string},
  "nickname": {string}
}
```


## 인증
### OAUTH2 인증 URL 발급
- url: GET /auth/url
- request
```
- query
provider={string}
```
- response
```
- header
content-type: application/json
- body
url: string
```
### Logout
- url: GET /auth/logout
- request
```
- query
provider={string}
```
- response
```
- header
content-type: application/json
- body
id: string
```
  