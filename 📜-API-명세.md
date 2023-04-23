## 공통 응답

### 유효성 검사 실패
#### Response
```json
{
    "_status": 409,
    "message": "올바른 정보를 입력해주세요!"
    "errors": [{
        "message": "${유효성 검사 부분에서 반환한 메시지}",
        "param": "${오류가 발생한 데이터 필드 명}"
    }]
}
```

#### 응답 예시
```json
{
    "_status": 409,
    "message": "올바른 정보를 입력해주세요!",
    "errors": [
        {
            "message": "아이디가 비어있어요.",
            "param": "username"
        },
        {
            "message": "비밀번호가 비어있어요.",
            "param": "password"
        }
    ]
}
```

## API 목록
### [auth/](#auth-1)
|API|Description|
|---|---|
|**POST** /api/auth/signup|[회원가입](#회원가입)|
|**POST** /api/auth/login|[로그인](#로그인)|
|**POST** /api/auth/logout|[로그아웃](#로그아웃)|
|**POST** /api/auth/verify|[로그인 토큰 검증](#로그인-토큰-검증)|

### [user/](#user-1)
|API|Description|
|---|---|
|**GET** /api/user/:userId|[사용자 상세 조회](#사용자-상세-조회)|
|**PUT** /api/user/:userId/profile|[사용자 프로필 변경](#사용자-프로필-변경)|
|**GET** /api/user/:userId/trade-history|[사용자의 교환 내역 조회](#사용자의-교환-내역-조회)|
|**GET** /api/user/:userId/shipping-address|[사용자의 배송 주소 목록 조회](#사용자의-배송-주소-목록-조회)|
|**POST** /api/user/:userId/shipping-address|[사용자의 배송 주소 등록](#사용자의-배송-주소-등록)|

### [group/](#group-1)
|API|Description|
|---|---|
|**GET** /api/group|[그룹 목록 조회](#그룹-목록-조회)|
|**POST** /api/group|[그룹 등록](#그룹-등록)|
|**GET** /api/group/:groupId|[그룹 상세 조회](#그룹-상세-조회)|
|**PUT** /api/group/:groupId|[그룹 수정](#그룹-수정)|
|**DELETE** /api/group/:groupId|[그룹 삭제](#그룹-삭제)|
|**POST** /api/group/:groupId/member|[멤버 추가](#멤버-추가)|

### [member/](#member-1)
|API|Description|
|---|---|
|**GET** /api/member|[멤버 목록 조회](#멤버-목록-조회)|
|**GET** /api/member/:memberId|[멤버 상세 조회](#멤버-상세-조회)|
|**PUT** /api/member/:memberId|[멤버 수정](#멤버-수정)|
|**DELETE** /api/member/:memberId|[멤버 삭제](#멤버-삭제)|

### [photo/](#photo-1)
|API|Description|
|---|---|
|**GET** /api/photo|[포토카드 목록 조회](#포토카드-목록-조회)|
|**POST** /api/photo|[포토카드 등록](#포토카드-등록)|
|**GET** /api/photo/:photocardId|[포토카드 상세 조회](#포토카드-상세-조회)|
|**PUT** /api/photo/:photocardId|[포토카드 수정](#포토카드-수정)|
|**DELETE** /api/photo/:photocardId|[포토카드 삭제](#포토카드-삭제)|


## auth/
### 회원가입
> **POST** /api/auth/signup
- 요청 받은 파라미터로 데이터베이스에 새로운 회원 정보를 생성합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|username|body|string|아이디|
|nickname|body|string|닉네임|
|password|body|string|비밀번호|
|passwordCheck|body|string|비밀번호 재확인|
#### Response
```json
{
    "_status": 200,
    "message": "${username} 아이디로 가입 성공했어요!"
}
```

### 로그인
> **POST** /api/auth/login
- 요청 받은 파라미터로 로그인하고 액세스 토큰을 요청합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|username|body|string|아이디|
|password|body|string|비밀번호|
#### Response
```json
{
    "_status": 200,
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
#### Response
```json
{
    "_status": 200,
    "message": "로그아웃 완료"
}
```
### 로그인 토큰 검증
> **POST** /api/auth/verify
- 리액트 앱이 맨 처음 실행되었을 때 브라우저가 갖고 있는 액세스 토큰이 유효한 것인지를 검증합니다.
#### Response
```json
{
    "_status": 200,
    "message": "로그인 인증 성공",
    "user": {
        "userId": "1",
        "username": "wannav",
        "role": "user",
        "strategy": "local",
    }
}
{
    "_status": 401,
    "message": "로그인 인증 실패"
}
```

## user/
### 사용자 상세 조회
> **GET** /api/user/:userId
- 사용자의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
#### Response
```json
{
    "_status": 200,
    "message": "사용자 상세 정보를 조회했어요.",
    "userId": "1",
    "username": "wannav",
    "role": "user",
    "strategy": "local"
}
{
    "_status": 404,
    "message": "해당 사용자의 데이터가 서버에 존재하지 않아요."
}
```

### 사용자 프로필 변경
> **PUT** /api/user/:userId/profile
- 사용자의 닉네임과 프로필 이미지를 변경합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
|nickname|body|string|닉네임|
|image|body|file|이미지 파일|
#### Response
```json
{
    "_status": 200
    "message": "프로필 정보를 수정했어요."
}
{
    "_status": 403
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404
    "message": "수정하려는 사용자의 데이터가 서버에 존재하지 않아요."
}
```

### 사용자의 교환 내역 조회
> **GET** /api/user/:userId/trade-history
- 사용자가 특정 기간동안 교환했던 내역을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
|filter|body|Object|검색 필터|
|filter.startDate|body|Date|조회 시작할 교환일|
|filter.endDate|body|Date|조회 종료할 교환일|
#### Response
```json
{
    "_status": 200,
    "message": "교환 내역을 조회했습니다.",
    "histories": [{
        "logId": 1,
        "voucherId": 1,
        "photo": {
            "photocardId": 1,
            "name": "MAP OF THE SOUL 7",
            "imageName": "1_41311514132.png",
            "groupData": {
                "groupId": 1,
                "name": "BTS"
            }
        },
        "originUser": {
            "userId": "1",
            "username": "wannav",
            "role": "user",
            "strategy": "local"
        },
        "destUser": {
            "userId": "2",
            "username": "user1",
            "role": "user",
            "strategy": "local"
        },
        "loggedTime": "2023-04-20T09:10:16.000Z",
    }]
}
{
    "_status": 403
    "message": "해당 기능을 사용할 권한이 없어요."
}
```

### 사용자의 배송 주소 목록 조회
> **GET** /api/user/:userId/shipping-address
- 사용자의 배송 주소 목록을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
#### Response
```json
{
    "_status": 200,
    "message": "해당 사용자의 배송지 목록을 조회했어요.",
    "addresses": [
        {
            "addressId": 2,
            "userId": 5,
            "name": "우리집",
            "recipient": "김영희",
            "contact": "010-3333-3333",
            "postcode": "11611",
            "address": "경기 의정부시 가금로 29 (지승메디컬프라자)",
            "addressDetail": "303호",
            "requirement": "부재 시 택배함에 놓아주세요.",
            "prime": 1
        },
        {
            "addressId": 3,
            "userId": 5,
            "name": "지하철",
            "recipient": "김영희",
            "contact": "010-3333-3333",
            "postcode": "11650",
            "address": "경기 의정부시 신흥로 237 (의정부경전철 의정부역)",
            "addressDetail": "",
            "requirement": "부재 시 경비실에 맡겨주세요.",
            "prime": 0
        }
    ]
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 사용자의 데이터가 서버에 존재하지 않아요."
}
```

### 사용자의 배송 주소 등록
> **POST** /api/user/:userId/shipping-address|
- 새로운 배송 주소를 등록합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
|name|body|string|배송지 이름|
|recipient|body|string|수령인 이름|
|contact|body|string|연락처|
|postcode|body|string|우편 번호|
|address|body|string|주소|
|addressDetail|body|string|상세 주소|
|requirement|body|string|배송 요청사항|
|prime|body|number|기본 배송지 여부|
#### Response
```json
{
    "_status": 200,
    "message": "새로운 배송지를 추가했어요."
}
{
    "_status": 400,
    "message": "배송지는 10개 까지만 추가할 수 있어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 사용자의 데이터가 서버에 존재하지 않아요."
}
```

## group/
### 그룹 목록 조회
> **GET** /api/group
- 서비스에서 취급하는 아이돌 그룹 멤버 목록을 조회합니다.
#### Response
```json
{
    "_status": 200
    "message": "그룹 목록을 조회했습니다.",
    "groups": [
        {
            "groupId": 1,
            "name": "BTS",
            "imageName": "1_1681736074708.png",
            "memberCount": 7
        },
        {
            "groupId": 2,
            "name": "TWICE",
            "imageName": "2_1681736193995.png",
            "memberCount": 9
        }
    ]
}
```

### 그룹 등록
> **POST** /api/group
- 새로운 아이돌 그룹을 등록합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|name|body|string|그룹 이름|
|image|body|file|로고 이미지 파일|
#### Response
```json
{
    "_status": 200,
    "message": "새로운 그룹을 등록했어요.'"
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
```

### 그룹 상세 조회
> **GET** /api/group/:groupId
- 특정 그룹의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|groupId|param|number|그룹 ID|
#### Response
```json
{
    "_status": 200,
    "message": "1번 그룹의 상세 정보를 조회했습니다.",
    "groupId": 1,
    "name": "BTS",
    "imageName": "1_1681736074708.png",
    "members": [
        {
            "groupId": 1,
            "memberId": 1,
            "name": "진",
            "photoCount": 29
        },
        {
            "groupId": 1,
            "memberId": 2,
            "name": "슈가",
            "photoCount": 29
        },
        {
            "groupId": 1,
            "memberId": 3,
            "name": "제이홉",
            "photoCount": 29
        }
    ]
}
{
    "_status": 404,
    "message": "해당 그룹의 데이터가 서버에 존재하지 않아요."
}
```

### 그룹 수정
> **PUT** /api/group/:groupId
- 그룹 정보를 수정합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|groupId|param|number|그룹 ID|
|name|body|string|그룹 이름|
|image|body|file|로고 이미지 파일|
#### Response
```json
{
    "_status": 400,
    "message": "그룹 정보를 수정했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 그룹을 찾지 못했어요."
}
```

### 그룹 삭제
> **DELETE** /api/group/:groupId
- 그룹을 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|groupId|param|number|그룹 ID|
#### Response
```json
{
    "_status": 200,
    "message": "그룹 BTS 을(를) 수정했어요."
}
{
    "_status": 400,
    "message": "해당 그룹의 멤버를 먼저 지워주세요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 그룹의 데이터가 서버에 존재하지 않아요."
}
```

### 멤버 추가
> **POST** /api/group/:groupId/member
- 해당 그룹에 새로운 멤버를 추가합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|groupId|param|number|그룹 ID|
|name|body|string|멤버 이름|
#### Response
```json
{
    "_status": 200,
    "message": "BTS 그룹에 새로운 멤버 진을(를) 추가했어요.",
    "memberId": 5
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "추가하려는 그룹을 찾지 못했어요."
}
```

## member/
### 멤버 목록 조회
> **GET** /api/member
- 모든 멤버 목록을 조회합니다.
#### Response
```json
{
    "_status": 200,
    "message": "모든 멤버 목록을 조회했습니다.",
    "members": [
        {
            "memberId": 1,
            "groupId": 1,
            "name": "진"
        },
        {
            "memberId": 7,
            "groupId": 1,
            "name": "RM"
        },
    ]
}
```

### 멤버 상세 조회
> **GET** /api/member/:memberId
- 특정 멤버의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|memberId|param|number|멤버 ID|
#### Response
```json
{
    "_status": 200,
    "message": "1번 멤버의 상세 정보를 조회했습니다.",
    "groupName": "BTS",
    "memberId": 1,
    "groupId": 1,
    "name": "진",
    "photoCount": 29
}
{
    "_status": 404,
    "message": "해당 멤버의 데이터가 서버에 존재하지 않아요."
}
```

### 멤버 수정
> **PUT** /api/member/:memberId
- 멤버 정보를 수정합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|memberId|param|number|멤버 ID|
|name|body|string|멤버 이름|
#### Response
```json
{
    "_status": 200,
    "message": "멤버 진치다가오타발생의 이름을 진(으)로 변경했어요.",
    "groupId": 1,
    "memberId": 1
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 멤버를 찾지 못했어요."
}
```

### 멤버 삭제
> **DELETE** /api/member/:memberId
- 멤버를 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|memberId|param|number|멤버 ID|
#### Response
```json
{
    "_status": 200,
    "message": "멤버 진 을(를) 삭제했어요.",
    "groupId": 1,
    "memberId": 1
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "삭제하려는 멤버를 찾지 못했어요."
}
```

## photo/
### 포토카드 목록 조회
> **GET** /api/photo
- 해당 검색 필터에 해당하는 포토카드 목록 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|pageParam|body|number|페이지 번호|
|filter|body|Object|검색 필터|
|filter.photoNames|body|string[]|조회할 포토카드 이름 목록|
|filter.groupIds|body|number[]|조회할 그룹 ID 목록|
|filter.memberIds|body|number[]|조회할 멤버 ID 목록|
#### Response
```json
{
    "_status": 200,
    "message": "포토카드 목록을 조회했습니다.",
    "photos": [
        {
            "photocardId": 257,
            "name": "PAGE TWO",
            "imageName": "257_1681914427268.png",
            "memberData": {
                "memberId": 13,
                "name": "미나"
            },
            "groupData": {
                "groupId": 2,
                "name": "TWICE"
            }
        },
        {
            "photocardId": 258,
            "name": "PAGE TWO",
            "imageName": "258_1681914427268.png",
            "memberData": {
                "memberId": 13,
                "name": "미나"
            },
            "groupData": {
                "groupId": 2,
                "name": "TWICE"
            }
        }
    ],
    "paging": {
        "pageParam": 0,
        "hasNextPage": true
    }
}
```

### 포토카드 등록
> **POST** /api/photo
- 새로운 포토카드 정보를 등록합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|groupId|body|number|추가할 대상 그룹 ID|
|memberId|body|number|추가할 대상 멤버 ID|
|names|body|string[]|추가할 포토카드의 이름 목록|
|images|body|file[]|추가할 포토카드의 이미지 파일 목록|
#### Response
```json
{
    "_status": 200,
    "message": "새로운 포토카드를 등록했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
```

### 포토카드 상세 조회
> **GET** /api/photo/:photocardId
- 특정 포토카드의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|photocardId|param|number|포토카드 ID|
#### Response
```json
{
    "_status": 200,
    "message": "257번 포토카드의 상세 정보를 조회했습니다.",
    "photocardId": 257,
    "name": "PAGE TWO",
    "imageName": "257_1681914427268.png",
    "memberData": {
        "memberId": 13,
        "name": "미나"
    },
    "groupData": {
        "groupId": 2,
        "name": "TWICE"
    }
}
{
    "_status": 404,
    "message": "해당 포토카드의 데이터가 서버에 존재하지 않아요.'"
}
```

### 포토카드 수정
> **PUT** /api/photo/:photocardId
- 포토카드 정보를 수정합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|photocardId|param|number|포토카드 ID|
|name|body|string|포토카드의 이름|
|image|body|file|포토카드의 이미지 파일|
#### Response
```json
{
    "_status": 200,
    "message": "포토카드 정보를 수정했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 포토카드의 데이터가 서버에 존재하지 않아요."
}
```

### 포토카드 삭제
> **DELETE** /api/photo/:photocardId
- 포토카드를 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|photocardId|param|number|포토카드 ID|
#### Response
```json
{
    "_status": 200,
    "message": "포토카드 BE 을(를) 삭제했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 포토카드의 데이터가 서버에 존재하지 않아요."
}
```



### 제목
> API정보
- 설명
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|userId|param|number|회원 PK|
#### Response
```json
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
```