## API 목록
|API|Description|
|---|---|
|**GET** /api/photo|[포토카드 목록 조회](#포토카드-목록-조회)|
|**POST** /api/photo|[포토카드 등록](#포토카드-등록)|
|**GET** /api/photo/:photocardId|[포토카드 상세 조회](#포토카드-상세-조회)|
|**PUT** /api/photo/:photocardId|[포토카드 수정](#포토카드-수정)|
|**DELETE** /api/photo/:photocardId|[포토카드 삭제](#포토카드-삭제)|
---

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
    "_status": 404,
    "message": "해당 포토카드의 데이터가 서버에 존재하지 않아요."
}
```