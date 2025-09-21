# NYTimes Project Workflow

## Overview
This project demonstrates a NYTimes workflow using:

- **Input Validation Module**
- **API Module**
- **Response Builder Module**

> ⚠️ The actual NYTimes API endpoint is currently not working (`500 Internal Server Error`).  
> For testing and submission, we use a **mock endpoint**: `https://httpbin.org/post`

## Folder Structure

NYTimesProject/
│
├── modules/
│ ├── InputValidation.json
│ ├── NYTimesAPImodule.json
│ ├── ResponseBuilder.json
│
├── README.md
└── run_test_curl.bat


## How to Test

1. Open terminal or command prompt.
2. Run the batch file:

```cmd
run_test_curl.bat

This will simulate a POST request to the mock server with sample data.

Mock API Info

URL: https://httpbin.org/post

Method: POST

Headers:

Content-Type: application/json

appId: biizep

appKey: dibogezrelsss1ivbqcu

transactionid: any unique UUID

Body:{
  "newField0": "Hello World"
}

The response will echo back the JSON you sent.


---

### 5️⃣ **run_test_curl.bat** (for Windows)
```bat
@echo off
curl -X POST "https://httpbin.org/post" ^
-H "Content-Type: application/json" ^
-H "appId: biizep" ^
-H "appKey: dibogezrelsss1ivbqcu" ^
-H "transactionid: 550e8400-e29b-41d4-a716-446655440000" ^
-d "{\"newField0\":\"Hello World\"}"
pause
