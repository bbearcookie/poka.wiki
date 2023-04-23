## 공통 응답
#### Response 409 (유효성 검사 실패)
```json
{
    "message": "올바른 정보를 입력해주세요!"
    "errors": {
        "message": "${유효성 검사 부분에서 반환한 메시지}",
        "param": "${오류가 발생한 데이터 필드 명}"
    }
}
```

## auth
|API|Description|
|---|---|
|**POST** /api/auth/signup|[회원가입](#회원가입-post-apiauthsignup)|
|**POST** /api/auth/login|[로그인](#)|
|**POST** /api/auth/logout|[로그아웃](#)|
|**POST** /api/auth/verify|[로그인 토큰 검증](#)|

### 회원가입 **POST** /api/auth/signup
- 요청 받은 파라미터로 데이터베이스에 새로운 회원 정보를 생성합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|username|string|아이디|
|nickname|string|닉네임|
|password|string|비밀번호|
|passwordCheck|string|비밀번호 재확인|

#### Response 200
```json
{
    "message": "${username} 아이디로 가입 성공했어요!"
}
```

#### Response 409
```json
{
    "message": "이미 사용중인 아이디에요.",
    "errors": {
        "message": "이미 사용중인 아이디에요.",
        "param": "username"
    }
}
```
