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

### 권한 실패
#### Response
```json
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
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

### [voucher/](#voucher-1)
|API|Description|
|---|---|
|**GET** /api/voucher|[소유권 목록 조회](#소유권-목록-조회)|
|**POST** /api/voucher|[소유권 발급](#소유권-발급)|
|**GET** /api/voucher/:voucherId|[소유권 상세 조회](#소유권-상세-조회)|
|**DELETE** /api/voucher/:voucherId|[소유권 삭제](#소유권-삭제)|
|**GET** /api/voucher/:voucherId/log|[소유권 기록 조회](#소유권-기록-조회)|
|**GET** /api/voucher/:voucherId/trade|[소유권으로 등록한 교환글 조회](#소유권으로-등록한-교환글-조회)|

### [trade/](#trade-1)
|API|Description|
|---|---|
|**GET** /api/trade|[교환글 목록 조회](#교환글-목록-조회)|
|**POST** /api/trade|[교환글 등록](#교환글-등록)|
|**GET** /api/trade/:tradeId|[교환글 상세 조회](#교환글-상세-조회)|
|**PUT** /api/trade/:tradeId|[교환글 수정](#교환글-수정)|
|**DELETE** /api/trade/:tradeId|[교환글 삭제](#교환글-삭제)|
|**GET** /api/trade/:tradeId/exchange|[교환 가능한 소유권 조회](#교환-가능한-소유권-조회)|
|**POST** /api/trade/:tradeId/exchange|[교환](#교환)|

### [shipping/](#shipping-1)
|API|Description|
|---|---|
|**PUT** /api/shipping/address/:addressId|[배송지 수정](#배송지-수정)|
|**DELETE** /api/shipping/address/:addressId|[배송지 삭제](#배송지-삭제)|
|**PATCH** /api/shipping/address/:addressId/prime|[기본 배송지 변경](#기본-배송지-변경)|
|**GET** /api/shipping/request|[배송 요청 목록 조회](#배송-요청-목록-조회)|
|**POST** /api/shipping/request|[배송 요청 등록](#배송-요청-등록)|
|**GET** /api/shipping/request/:requestId|[배송 요청 상세 조회](#배송-요청-상세-조회)|
|**DELETE** /api/shipping/request/:requestId|[배송 요청 삭제](#배송-요청-삭제)|
|**POST** /api/shipping/request/:requestId/payment|[결제 검증](#결제-검증)|
|**POST** /api/shipping/request/:requestId/refund|[결제 환불](#결제-환불)|
|**POST** /api/shipping/request/:requestId/approve|[발송 완료 처리](#발송-완료-처리)|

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
|pageParam|query|number|페이지 번호|
|filter|query|Object|검색 필터|
|filter.photoNames|query|string[]|조회할 포토카드 이름 목록|
|filter.groupIds|query|number[]|조회할 그룹 ID 목록|
|filter.memberIds|query|number[]|조회할 멤버 ID 목록|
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

## voucher/
### 소유권 목록 조회
> **GET** /api/voucher
- 해당 검색 필터에 해당하는 소유권 목록 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|pageParam|query|number|페이지 번호|
|filter|query|Object|검색 필터|
|filter.photoNames|query|string[]|조회할 포토카드 이름 목록|
|filter.userNames|query|string[]|조회할 소유자 아이디 목록|
|filter.groupIds|query|number[]|조회할 그룹 ID 목록|
|filter.memberIds|query|number[]|조회할 멤버 ID 목록|
|filter.excludeVoucherIds|query|number[]|조회에서 제외할 소유권 ID 목록|
|filter.voucherState|query|"all" or "available" or "trading" or "shipping" or "shipped"|조회할 소유권 상태|
#### Response
```json
{
    "_status": 200,
    "message": "소유권 목록을 조회했습니다.",
    "vouchers": [
        {
            "voucherId": 23,
            "state": "trading",
            "createdTime": "2023-04-21T17:17:10.000Z",
            "photo": {
                "photocardId": 207,
                "name": "SIGNAL",
                "imageName": "207_1681899933197.png",
                "groupData": {
                    "groupId": 2,
                    "name": "TWICE"
                },
                "memberData": {
                    "memberId": 9,
                    "name": "정연"
                }
            },
            "owner": {
                "userId": 4,
                "username": "user1",
                "nickname": "교환매니아",
                "imageName": "4_1681972498621.png"
            }
        }
    ],
    "paging": {
        "pageParam": 0,
        "hasNextPage": true
    }
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
```

### 소유권 발급
> **POST** /api/voucher
- 관리자가 회원에게 포토카드 교환 기능에서 사용할 수 있는 소유권을 발급합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|username|body|string|사용자 아이디|
|vouchers|body|Array|발급할 소유권 목록|
|vouchers.photocardId|body|number|발급할 소유권의 포토카드 ID|
|vouchers.amount|body|number|발급할 소유권의 갯수|
#### Response
```json
{
    "_status": 200,
    "message": "wannav 사용자에게 소유권을 발급했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "가입되지 않은 사용자에요."
}
```

### 소유권 상세 조회
> **GET** /api/voucher/:voucherId
- 특정 소유권의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherId|param|number|소유권 ID|
#### Response
```json
{
    "_status": 200,
    "message": "23번 소유권의 상세 정보를 조회했습니다.",
    "voucherId": 23,
    "state": "trading",
    "createdTime": "2023-04-21T17:17:10.000Z",
    "photo": {
        "photocardId": 207,
        "name": "SIGNAL",
        "imageName": "207_1681899933197.png",
        "groupData": {
            "groupId": 2,
            "name": "TWICE"
        },
        "memberData": {
            "memberId": 9,
            "name": "정연"
        }
    },
    "owner": {
        "userId": 4,
        "username": "user1",
        "nickname": "교환매니아",
        "imageName": "4_1681972498621.png"
    }
}
{
    "_status": 404,
    "message": "해당 소유권의 데이터가 서버에 존재하지 않아요."
}
```

### 소유권 삭제
> **DELETE** /api/voucher/:voucherId
- 소유권을 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherId|param|number|소유권 ID|
#### Response
```json
{
    "_status": 200,
    "message": "wannav 회원의 THE STORY BEGINS 소유권을 삭제했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 소유권의 데이터가 서버에 존재하지 않아요."
}
```

### 소유권 기록 조회
> **GET** /api/voucher/:voucherId/log
- 특정 소유권의 발급, 교환, 발송 내역을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherId|param|number|소유권 ID|
|pageParam|query|number|페이지 번호|
#### Response
```json
{
    "_status": 200,
    "message": "소유권의 기록을 조회했어요.",
    "logs": [
        {
            "logId": 37,
            "type": "shipped",
            "voucherId": 20,
            "originUserId": 5,
            "destUserId": null,
            "loggedTime": "2023-04-20T09:05:11.000Z"
        },
        {
            "logId": 28,
            "type": "traded",
            "voucherId": 20,
            "originUserId": 4,
            "destUserId": 5,
            "loggedTime": "2023-04-20T06:30:33.000Z"
        },
        {
            "logId": 24,
            "type": "issued",
            "voucherId": 20,
            "originUserId": 4,
            "destUserId": null,
            "loggedTime": "2023-04-20T06:30:12.000Z"
        }
    ],
    "paging": {
        "pageParam": "0",
        "hasNextPage": false
    }
}
{
    "_status": 404,
    "message": "해당 소유권의 데이터가 서버에 존재하지 않아요."
}
```

### 소유권으로 등록한 교환글 조회
> **GET** /api/voucher/:voucherId/trade
- 특정 소유권으로 등록한 교환글 중에서 아직 교환이 완료되지 않은 교환글을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherId|param|number|소유권 ID|
#### Response
```json
{
    "_status": 200,
    "message": "교환글을 조회했어요.",
    "tradeId": 5,
    "userId": 5,
    "state": "trading",
    "amount": 1,
    "writtenTime": "2023-04-20T06:17:29.000Z",
    "tradedTime": null,
    "voucher": {
        "voucherId": 15,
        "photocardId": 171,
        "name": "PROOF",
        "imageName": "171_1681838478058.png",
        "groupData": {
            "groupId": 1,
            "name": "BTS"
        },
        "memberData": {
            "memberId": 6,
            "name": "V"
        }
    }
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 소유권으로 작성된 교환글이 존재하지 않아요."
}
```

## trade/
### 교환글 목록 조회
> **GET** /api/trade
- 해당 검색 필터에 해당하는 소유권 목록 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|pageParam|query|number|페이지 번호|
|filter|query|Object|검색 필터|
|filter.groupId|query|number|조회할 교환글이 등록된 대상 그룹 ID|
|filter.memberId|query|number|조회할 교환글이 등록된 대상 멤버 ID|
|filter.userId|query|number|교환글 등록자 회원 PK|
|filter.excludeUserId|query|number|조회에서 제외할 교환글 등록자 회원 PK|
|filter.state|query|"all" or "trading" or "traded"|조회할 소유권 상태|
#### Response
```json
{
    "_status": 200,
    "message": "거래글 목록을 조회했습니다.",
    "trades": [
        {
            "tradeId": 9,
            "state": "trading",
            "amount": 2,
            "writtenTime": "2023-04-21T17:18:04.000Z",
            "tradedTime": null,
            "voucher": {
                "voucherId": 23,
                "photocardId": 207,
                "name": "SIGNAL",
                "imageName": "207_1681899933197.png",
                "groupData": {
                    "groupId": 2,
                    "name": "TWICE"
                },
                "memberData": {
                    "memberId": 9,
                    "name": "정연"
                }
            },
            "author": {
                "userId": 4,
                "username": "user1",
                "nickname": "교환매니아",
                "imageName": "4_1681972498621.png"
            },
            "wantcards": [
                {
                    "photocardId": 3,
                    "name": "BE",
                    "imageName": "3_1681736475429.png",
                    "memberData": {
                        "memberId": 1,
                        "name": "진"
                    },
                    "groupData": {
                        "groupId": 1,
                        "name": "BTS"
                    }
                },
                {
                    "photocardId": 5,
                    "name": "BUTTER",
                    "imageName": "5_1681736475431.png",
                    "memberData": {
                        "memberId": 1,
                        "name": "진"
                    },
                    "groupData": {
                        "groupId": 1,
                        "name": "BTS"
                    }
                }
            ]
        }
    ],
    "paging": {
        "pageParam": 0,
        "hasNextPage": false
    }
}
```

### 교환글 등록
> **POST** /api/trade
- 교환글을 등록합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherId|body|number|교환에 등록할 소유권 ID|
|wantPhotocardIds|body|number[]|받으려는 포토카드 ID 목록|
|amount|body|number|교환의 대가로 받으려는 포토카드 갯수|
#### Response
```json
{
    "_status": 200,
    "message": "교환글을 작성했어요."
}
{
    "_status": 400,
    "message": "사용하려는 소유권이 이용 가능한 상태가 아니에요."
}
{
    "_status": 400,
    "message": "사용하려는 소유권이 당신의 것이 아니에요."
}
{
    "_status": 400,
    "message": "받을 포토카드는 등록할 소유권과 같은 종류일 수 없어요."
}
{
    "_status": 404,
    "message": "받을 포토카드의 정보가 올바르지 않아요."
}
{
    "_status": 404,
    "message": "로그인한 사용자의 정보가 올바르지 않아요."
}
{
    "_status": 404,
    "message": "사용하려는 소유권이 존재하지 않아요."
}
```

### 교환글 상세 조회
> **GET** /api/trade/:tradeId
- 특정 교환글의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|tradeId|param|number|교환글 ID|
#### Response
```json
{
    "_status": 200,
    "message": "교환글을 조회했어요.",
    "tradeId": 10,
    "userId": 4,
    "state": "trading",
    "amount": 1,
    "writtenTime": "2023-04-21T17:24:49.000Z",
    "tradedTime": null,
    "voucher": {
        "voucherId": 24,
        "photocardId": 30,
        "name": "BE",
        "imageName": "30_1681837915650.png",
        "groupData": {
            "groupId": 1,
            "name": "BTS"
        },
        "memberData": {
            "memberId": 2,
            "name": "슈가"
        }
    },
    "wantcards": [
        {
            "photocardId": 11,
            "name": "LOVE YOURSELF_ HER",
            "imageName": "11_1681736475532.png",
            "memberData": {
                "memberId": 1,
                "name": "진"
            },
            "groupData": {
                "groupId": 1,
                "name": "BTS"
            }
        }
    ],
    "author": {
        "userId": 4,
        "username": "user1",
        "nickname": "교환매니아",
        "imageName": "4_1681972498621.png",
        "role": "user"
    }
}
{
    "_status": 404,
    "message": "조회하려는 교환글이 존재하지 않아요."
}
{
    "_status": 404,
    "message": "작성자 정보가 존재하지 않아요."
}
```

### 교환글 수정
> **PUT** /api/trade/:tradeId
- 교환글을 수정합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|tradeId|param|number|교환글 ID|
|wantPhotocardIds|body|number[]|받으려는 포토카드 ID 목록|
|amount|body|number|교환의 대가로 받으려는 포토카드 갯수|
#### Response
```json
{
    "_status": 200,
    "message": "교환글을 수정했어요."
}
{
    "_status": 400,
    "message": "이미 교환이 완료된 교환글은 삭제할 수 없어요."
}
{
    "_status": 400,
    "message": "받을 포토카드는 등록할 소유권과 같은 종류일 수 없어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 교환글이 존재하지 않아요."
}
{
    "_status": 404,
    "message": "로그인한 사용자의 정보가 올바르지 않아요."
}
{
    "_status": 404,
    "message": "받을 포토카드의 정보가 올바르지 않아요."
}
```

### 교환글 삭제
> **DELETE** /api/trade/:tradeId
- 교환글을 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|tradeId|param|number|교환글 ID|
#### Response
```json
{
    "_status": 200,
    "message": "교환글을 삭제했어요."
}
{
    "_status": 400,
    "message": "이미 교환이 완료된 교환글은 삭제할 수 없어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "삭제하려는 교환글이 존재하지 않아요."
}
```

### 교환 가능한 소유권 조회
> **GET** /api/trade/:tradeId/exchange
- 로그인 된 사용자가 해당 교환글이 원하는 소유권 중에서 자신이 가진 소유권을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|tradeId|param|number|교환글 ID|
#### Response
```json
{
    "_status": 200,
    "message": "교환 가능한 소유권을 조회했어요.",
    "vouchers": [
        {
            "voucherId": 26,
            "state": "available",
            "createdTime": "2023-04-21T17:28:39.000Z",
            "photo": {
                "photocardId": 23,
                "name": "MAP OF THE SOUL_ 7",
                "imageName": "23_1681837800724.png",
                "groupData": {
                    "groupId": 1,
                    "name": "BTS"
                },
                "memberData": {
                    "memberId": 1,
                    "name": "진"
                }
            },
            "owner": {
                "userId": 5,
                "username": "wannav",
                "nickname": "와나비",
                "imageName": "5_1681972320438.jpg"
            }
        },
        {
            "voucherId": 25,
            "state": "available",
            "createdTime": "2023-04-21T17:28:39.000Z",
            "photo": {
                "photocardId": 25,
                "name": "MAP OF THE SOUL_ 7",
                "imageName": "25_1681837800744.png",
                "groupData": {
                    "groupId": 1,
                    "name": "BTS"
                },
                "memberData": {
                    "memberId": 1,
                    "name": "진"
                }
            },
            "owner": {
                "userId": 5,
                "username": "wannav",
                "nickname": "와나비",
                "imageName": "5_1681972320438.jpg"
            }
        }
    ]
}
{
    "_status": 400,
    "message": "이미 교환이 완료된 교환글이에요."
}
{
    "_status": 400,
    "message": "보유하고 있는 조건에 맞는 소유권이 부족해요."
}
{
    "_status": 403,
    "message": "자신이 작성한 교환글이에요."
}
{
    "_status": 404,
    "message": "해당 교환글이 존재하지 않아요."
}
```

### 교환
> **POST** /api/trade/:tradeId/exchange
- 사용자가 자신의 소유권을 사용해서 특정 교환글을 등록한 작성자의 소유권과 교환합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|tradeId|param|number|교환글 ID|
|voucherIds|body|number[]|사용할 소유권 ID 목록|
#### Response
```json
{
    "_status": 200,
    "message": "교환이 완료되었어요."
}
{
    "_status": 400,
    "message": "이미 교환이 완료된 교환글이에요."
}
{
    "_status": 400,
    "message": "교환글의 작성자가 소유권의 실 소유주가 아니에요."
}
{
    "_status": 400,
    "message": "사용하려는 소유권이 교환 가능한 상태가 아니에요."
}
{
    "_status": 403,
    "message": "자신이 작성한 교환글을 대상으로는 교환을 시도할 수 없어요."
}
{
    "_status": 403,
    "message": "사용할 소유권을 ${amount}개 선택해주세요."
}
{
    "_status": 403,
    "message": "사용하려는 소유권이 당신의 것이 아니에요."
}
{
    "_status": 404,
    "message": "해당 교환글이 존재하지 않아요."
}
{
    "_status": 404,
    "message": "교환글의 소유권이 존재하지 않아요."
}
{
    "_status": 404,
    "message": "사용하려는 소유권이 존재하지 않아요."
}
```

## shipping/
### 배송지 수정
> **PUT** /api/shipping/address/:addressId
- 배송지 정보를 수정합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|addressId|param|number|배송지 ID|
|address|body|Object|수정할 주소 정보|
|address.name|body|string|배송지 이름|
|address.recipient|body|string|수령인 이름|
|address.contact|body|string|연락처|
|address.postcode|body|string|우편 번호|
|address.address|body|string|주소|
|address.addressDetail|body|string|상세 주소|
|address.requirement|body|string|배송 요청사항|
|address.prime|body|number|기본 배송지 여부|
#### Response
```json
{
    "_status": 200,
    "message": "배송지 정보를 수정했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 배송지의 데이터가 서버에 존재하지 않아요."
}
```

### 배송지 삭제
> **DELETE** /api/shipping/address/:addressId
- 배송지를 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|addressId|param|number|배송지 ID|
#### Response
```json
{
    "_status": 200,
    "message": "배송지 삭제했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "삭제하려는 배송지의 데이터가 서버에 존재하지 않아요."
}
```

### 기본 배송지 변경
> **PATCH** /api/shipping/address/:addressId/prime
- 자신의 기본 배송지를 변경합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|addressId|param|number|배송지 ID|
#### Response
```json
{
    "_status": 200,
    "message": "기본 배송지를 변경했어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "수정하려는 배송지의 데이터가 서버에 존재하지 않아요."
}
```

### 배송 요청 목록 조회
> **GET** /api/shipping/request
- 해당 검색 필터에 해당하는 배송 요청 목록을 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|pageParam|query|number|페이지 번호|
|filter|query|Object|검색 필터|
|filter.userNames|query|string[]|조회할 요청자 아이디 목록|
|filter.shippingState|query|"all" or "waiting" or "shipped"|조회할 요청의 배송 상태|
|filter.paymentState|query|"all" or "waiting" or "paid" or "forgeried"|조회할 요청의 결제 상태|
#### Response
```json
{
    "_status": 200,
    "message": "배송 요청 목록을 조회했어요.",
    "shippings": [
        {
            "requestId": 6,
            "state": "waiting",
            "writtenTime": "2023-04-21T17:49:16.000Z",
            "address": {
                "recipient": "김영희",
                "contact": "010-3333-3333",
                "postcode": "11611",
                "address": "경기 의정부시 가금로 29 (지승메디컬프라자)",
                "addressDetail": "303호",
                "requirement": "부재 시 택배함에 놓아주세요."
            },
            "payment": {
                "state": "waiting"
            },
            "author": {
                "userId": 5,
                "username": "wannav",
                "nickname": "와나비",
                "imageName": "5_1681972320438.jpg"
            },
            "voucher": {
                "amount": 2,
                "represent": {
                    "name": "BUTTER",
                    "imageName": "149_1681838478041.png"
                }
            }
        }
    ],
    "paging": {
        "pageParam": 0,
        "hasNextPage": false
    }
}
```

### 배송 요청 등록
> **POST** /api/shipping/request
- 자신의 실물 포토카드 수령 의사를 관리자가 확인할 수 있게끔 배송 요청을 등록합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|voucherIds|body|number[]|배송 받으려는 소유권 ID 목록|
|address|body|Object|수정할 주소 정보|
|address.name|body|string|배송지 이름|
|address.recipient|body|string|수령인 이름|
|address.contact|body|string|연락처|
|address.postcode|body|string|우편 번호|
|address.address|body|string|주소|
|address.addressDetail|body|string|상세 주소|
|address.requirement|body|string|배송 요청사항|
|address.prime|body|number|기본 배송지 여부|
#### Response
```json
{
    "_status": 200,
    "message": "배송 요청글을 작성했어요. 이어서 배송비를 결제해주세요.",
    "requestId": 5
}
{
    "_status": 403,
    "message": "당신의 소유권이 아니에요."
}
{
    "_status": 403,
    "message": "배송 요청하려는 소유권 중에 이용가능 상태가 아닌 소유권이 있어요."
}
{
    "_status": 404,
    "message": "사용하려는 소유권을 찾지 못했어요."
}
```

### 배송 요청 상세 조회
> **GET** /api/shipping/request/:requestId
- 배송 요청의 상세 정보를 조회합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|requestId|param|number|배송 요청 ID|
#### Response
```json
{
    "_status": 200,
    "message": "배송 요청 상세 정보를 조회했어요.",
    "shipping": {
        "requestId": 6,
        "state": "waiting",
        "writtenTime": "2023-04-21T17:49:16.000Z",
        "address": {
            "recipient": "김영희",
            "contact": "010-3333-3333",
            "postcode": "11611",
            "address": "경기 의정부시 가금로 29 (지승메디컬프라자)",
            "addressDetail": "303호",
            "requirement": "부재 시 택배함에 놓아주세요."
        },
        "payment": {
            "paymentId": 6,
            "merchantUID": "6eeedbf9b1ac5172b408e933f422c353cdbf9839",
            "impUID": null,
            "amount": 100,
            "state": "waiting"
        },
        "author": {
            "userId": 5,
            "username": "wannav",
            "nickname": "와나비",
            "imageName": "5_1681972320438.jpg"
        }
    },
    "vouchers": [
        {
            "voucherId": 9,
            "state": "shipping",
            "createdTime": "2023-04-19T14:51:11.000Z",
            "photo": {
                "photocardId": 149,
                "name": "BUTTER",
                "imageName": "149_1681838478041.png",
                "groupData": {
                    "groupId": 1,
                    "name": "BTS"
                },
                "memberData": {
                    "memberId": 6,
                    "name": "V"
                }
            },
            "owner": {
                "userId": 5,
                "username": "wannav",
                "nickname": "와나비",
                "imageName": "5_1681972320438.jpg"
            }
        },
        {
            "voucherId": 10,
            "state": "shipping",
            "createdTime": "2023-04-19T14:51:11.000Z",
            "photo": {
                "photocardId": 151,
                "name": "LOVE YOURSELF_ ANSWER",
                "imageName": "151_1681838478042.png",
                "groupData": {
                    "groupId": 1,
                    "name": "BTS"
                },
                "memberData": {
                    "memberId": 6,
                    "name": "V"
                }
            },
            "owner": {
                "userId": 5,
                "username": "wannav",
                "nickname": "와나비",
                "imageName": "5_1681972320438.jpg"
            }
        }
    ]
}
{
    "_status": 404,
    "message": "해당 배송 요청을 찾지 못했어요."
}
```

### 배송 요청 삭제
> **DELETE** /api/shipping/request/:requestId
- 배송 요청을 삭제합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|requestId|param|number|배송 요청 ID|
#### Response
```json
{
    "_status": 200,
    "message": "배송 요청을 취소했어요.",
    "voucherIds": [5, 13]
}
{
    "_status": 400,
    "message": "아직 미결제 상태인 경우에만 삭제할 수 있어요."
}
{
    "_status": 400,
    "message": "관리자가 이미 배송처리한 경우에는 삭제할 수 없어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 배송 요청을 찾지 못했어요."
}
```

### 결제 검증
> **POST** /api/shipping/request/:requestId/payment
- 리액트 앱에서 아임포트 모듈을 통해 결제한 정보가 위변조 없이 정확하게 되었는지를 확인하고, 결제 상태를 데이터베이스에 업데이트 합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|requestId|param|number|배송 요청 ID|
|impUID|body|string|아임포트 결제 고유 ID|
#### Response
```json
{
    "_status": 200,
    "message": "배송비가 결제되었어요."
}
{
    "_status": 200,
    "message": "위조된 결과가 확인되었어요."
}
{
    "_status": 404,
    "message": "해당 배송 요청을 찾지 못했어요."
}
{
    "_status": 404,
    "message": "포트원 결제 정보를 찾지 못했어요."
}
```

### 결제 환불
> **POST** /api/shipping/request/:requestId/refund
- 배송 요청하기 위해 결제했던 배송비를 취소하고 환불 처리합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|requestId|param|number|배송 요청 ID|
#### Response
```json
{
    "_status": 200,
    "message": "결제 금액이 환불되었어요."
}
{
    "_status": 400,
    "message": "${아임포트 결제 모듈로부터 받은 처리 오류 메시지}"
}
{
    "_status": 400,
    "message": "관리자가 이미 배송 처리한 경우에는 취소할 수 없어요."
}
{
    "_status": 403,
    "message": "해당 기능을 사용할 권한이 없어요."
}
{
    "_status": 404,
    "message": "해당 배송 요청을 찾지 못했어요."
}
{
    "_status": 404,
    "message": "해당 결제 정보를 찾지 못했어요."
}
```

### 발송 완료 처리
> **POST** /api/shipping/request/:requestId/approve
- 관리자가 배송 요청에 대해서 적절하게 발송하고, 그에 따라 배송 요청의 상태를 발송 완료로 변경합니다.
#### Request Parameters
|Parameter|Target|Type|Description|
|---|---|---|---|
|requestId|param|number|배송 요청 ID|
#### Response
```json
{
    "_status": 200,
    "message": "발송 완료 처리 되었어요."
}
{
    "_status": 400,
    "message": "이미 완료 처리된 요청이에요."
}
{
    "_status": 400,
    "message": "아직 결제되지 않은 배송 요청은 발송 완료할 수 없어요."
}
{
    "_status": 404,
    "message": "해당 배송 요청을 찾지 못했어요."
}
```