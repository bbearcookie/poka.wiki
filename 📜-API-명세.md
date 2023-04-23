## 공통 응답
#### Response 409 (유효성 검사 실패시)
```json
{
    "message": "올바른 정보를 입력해주세요!"
    "errors": {
        "message": "${유효성 검사 부분에서 반환한 메시지}",
        "param": "${오류가 발생한 데이터 필드 명}"
    }
}
```
<span style="colod: red">red</span>
## API 목록
|API|Description|
|---|---|
|**POST** /api/auth/signup|[회원가입](#회원가입)|
|**POST** /api/auth/login|[로그인](#로그인)|
|**POST** /api/auth/logout|[로그아웃](#로그아웃)|
|**POST** /api/auth/verify|[로그인 토큰 검증](#로그인-토큰-검증)|

## auth

### 회원가입
> **POST** /api/auth/signup
- 요청 받은 파라미터로 데이터베이스에 새로운 회원 정보를 생성합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|username|string|아이디|
|nickname|string|닉네임|
|password|string|비밀번호|
|passwordCheck|string|비밀번호 재확인|

<b style="color: blue">lol</b>
#### <span style="color: green">Response 200</span>
```json
{
    "message": "${username} 아이디로 가입 성공했어요!"
}
```

### 로그인
> **POST** /api/auth/login
- 요청 받은 파라미터로 로그인하고 액세스 토큰을 요청합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|username|string|아이디|
|password|string|비밀번호|

#### Response 200
```json
{
    "message": "로그인 성공!",
    "user": {
        "userId": "1",
        "username": "wannav",
        "role": "user",
        "strategy": "local",
    }
}
```

### 로그아웃
> **POST** /api/auth/logout
- 브라우저의 `httpOnly` 쿠키에 보관된 사용자의 액세스 토큰 정보를 삭제합니다.

#### Response 200
```json
{
    "message": "로그아웃 완료"
}
```

### 로그인 토큰 검증
> **POST** /api/auth/verify
- 리액트 앱이 맨 처음 실행되었을 때 브라우저가 갖고 있는 액세스 토큰이 유효한 것인지를 검증합니다.

#### Response 200
```json
{
    "message": "로그인 인증 성공",
    "user": {
        "userId": "1",
        "username": "wannav",
        "role": "user",
        "strategy": "local",
    }
}
```

#### Response 401
```json
{
    "message": "로그인 인증 실패"
}
```