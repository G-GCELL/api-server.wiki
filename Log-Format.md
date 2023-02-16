## 1. **API Log**

- Format

```
[{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] {HTTP_METHOD} {API_URI}, {RESULT}, [{STATUS}], times-{TIME}, input: {DTO}
```

- Example

```
성공) [API-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] POST /excels, success[200], times-1000ms, input: { fileName : null }
실패) [API-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] POST /excels, fail[14041], times-1000ms, input: { fileName : null }
```

## 2. **Error Log**

- Format

```
[{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] {CLASS_NAME}-{METHOD_NAME}, cause: {EXCEPTION_NAME}, message: {MESSAGE}
```

- Example

```
[API-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] ExcelInfoService-createNewExcelInfo, cause: IOException, message: "ioException_message"
```

## 3. **Message Broker Log**

- Format

```
전송 성공) [{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] ({EXCHANGE}) -----> ({QUEUE_NAME}), input: {DTO}
전송 실패) [{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] ({EXCHANGE}) --X--> ({QUEUE_NAME}), cause: {EXCEPTION_NAME}, message: {MESSAGE}, input: {DTO}
수신 완료) [{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] ({EXCHANGE}) -----> ({QUEUE_NAME}), input: {DTO}
작업 완료) [{SERVER_NAME}] {LOCAL_DATE_TIME} [{TRACE_ID}] type: {TYPE_NAME}, times-{TIME}
```

- Example

```
[API-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] (gcell) -----> (gcell.create_request), input: { fileName : null }
[API-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] (gcell) --X--> (gcell.create_request), cause: IOException, message: "ioException_message", input: { fileName : null }
[EXCEL-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] (gcell) -----> (gcell.create_request), { fileName : null }
[EXCEL-SERVER-1] 2023-02-13T10:16:13.381+09:00 [ad17fe] type: CREATE_EXCEL, times-11000ms
```