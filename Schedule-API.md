# Schedule API(Json Protocol)

## 일정을 등록하는 API
### Request
- end point : GET /v1/schedule/register

### Response
#### success
- Http status code : 200
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 200 | Integer | 응답코드 |
| msg | OK | String | 응답메시지 |
| result | result 값 참조 | json object | 결과 값 |

- result
```json
{
  "result": {
    "id": 1,
    "name": "구로역 팬싸인회",
    "start_date": "2018-12-31T18:00:00",
    "end_date": "2018-12-31T20:00:00",
    "location": "구로역 3번 출구",
    "notification": true,
    "url": "http://bts.ibighit.com/"
  }
}

```
#### fail
- Http status code : 500
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 500 | Integer | 응답코드 |
| msg | Internal Server Error | String | 응답메시지 |

