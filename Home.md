## MUNCHKIN API

### HOST
* dev: http://localhost:9002

### Request

모든 요청은 Authorization 헤더를 가져야 하며 Bearer 타입의 인증이 필요합니다. 발급받은 access token 을 이용해주세요.
- Request Header: Authorization: Bearer access_token

## Index

* [인증(Auth)](#인증)
* [멤버(Member)](#멤버)
* [아티클(Article)](#아티클) : 릴레이 본문
* [콘텐츠(Content)](#콘텐츠) : 릴레이 내용들

## 인증

### 로그인
**POST /auth**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| id                   | String  | `true`   | apple login 후 취득한 고유 식별자    |  


_output_

```
{
    "status": "success",
    "data": {
        "token": "eyXVCJ9.eyJpZCI1fQ.02g"
    }
}
```

### 로그아웃
**DELETE /auth**

## 멤버

### 멤버 정보 조회
**GET /members**

_output_

```
{
    "status": "success",
    "data": {
        "memberId": 11,
        "loginId": "sungjun",
        "nickname": "test",
        "loginService": "apple",
        "age": 0,
        "gender": 0,
        "icon": "https://gravatar.com/avatar/eeb36c33632871e22a7614b79e7275a9?d=identicon",
        "role": "member",
        "disabled": 0,
        "createdAt": "2020-01-26T05:50:09.000Z",
        "updatedAt": "2020-01-26T06:40:33.000Z",
        "deletedAt": null
    }
}
```

### 멤버 정보 수정
**PATCH /members**
- PATCH로 동작하기 때문에 수정이 필요한 필드만 요청하시면 됩니다.

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| nickname             | String  |          | 닉네임                            |  
| age                  | Integer |          | 나이                             |  
| gender               | Integer |          | 성별                             |  

```
{
	"nickname": "테스트닉네임"
}
```

_output_

```
{
    "status": "success",
    "data": {
        "memberId": 11,
        "loginId": "sungjun",
        "nickname": "test",
        "loginService": "apple",
        "age": 0,
        "gender": 0,
        "icon": "https://gravatar.com/avatar/eeb36c33632871e22a7614b79e7275a9?d=identicon",
        "role": "member",
        "disabled": 0,
        "createdAt": "2020-01-26T05:50:09.000Z",
        "updatedAt": "2020-01-26T06:40:33.000Z",
        "deletedAt": null
    }
}
```

### 멤버 팔로잉
**POST /members/:memberId/follow**
* memberId: 팔로우 할 대상

_output_

```
{
  "status": "success",
  "data": {
    "created": true
  }
}
```


### 멤버 언팔로잉
**DELETE /members/:memberId/follow**
* memberId: 언팔로우 할 대상

_output_

```
{
  "status": "success",
  "data": {
    "deleted": true
  }
}
```

### 멤버 팔로워, 팔로잉 목록 조회
**GET /members/follow**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| type                 | String  | `true`   | follwer 또는 following           |
| start                | Integer |          | paging (default 0)              |
| count                | Integer |          | paging (default 10)             |

- e.g. /members/follow?type=follower&start=0&count=10 // 팔로워 목록 조회
- e.g. /members/follow?type=following&start=0&count=10 // 팔로잉 목록 조회

_output_

```
{
    "status": "success",
    "data": {
        "total": 1,
        "items": [
            {
                "memberId": 2,
                "loginId": "sungjun2",
                "nickname": "",
                "loginService": "apple",
                "age": 0,
                "gender": 0,
                "icon": "https://gravatar.com/avatar/fae3242f975d089c8512432e3f20df99?d=identicon",
                "role": "member",
                "disabled": 0,
                "createdAt": "2020-01-26T10:28:48.000Z",
                "updatedAt": "2020-01-26T10:28:48.000Z",
                "deletedAt": null
            }
        ],
        "start": 0,
        "count": 10
    }
}
```


### 멤버 좋아요 아티클 목록 조회
**GET /members/wish-articles**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| start                | Integer |          | paging (default 0)              |
| count                | Integer |          | paging (default 10)             |

_output_

```
{
    "status": "success",
    "data": {
        "items": [
            {
                "articleId": 2,
                "memberId": 1,
                "title": "테스트 제목",
                "mainText": "테스트 본문 입니다",
                "wishCount": 0,
                "viewCount": 0,
                "createdAt": "2020-01-19T06:16:25.000Z",
                "updatedAt": "2020-01-19T06:16:25.000Z",
                "deletedAt": null
            },
        ],
        "total": 8,
        "start": 0,
        "count": 10
    }
}
```

## 아티클

### 아티클 생성
**POST /articles**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| title                | String  | `true`   | 제목                             |  
| mainText             | String  | `true`   | 본문                             |  
| letterNumber         | Integer |          | 글자 수 조건 (default 50)          |  
| finishCondition      | Integer |          | 글 완료 조건 (default 50)          |  
| tags                 | Array   | `true`   | 해시 태그 (5개 이하)                |  

```
{
	"title": "테스트 제목",
	"mainText": "테스트 본문 입니다",
	"letterNumber": 50,
	"finishCondition": 10,
	"tags": ["테스트1", "테스트2", "테스트3", "테스트4", "테스트5"]
}
```

_output_

```
{
    "status": "success",
    "data": {
        "articleId": 8,
        "memberId": 1,
        "title": "테스트 제목",
        "mainText": "테스트 본문 입니다",
		"image": "",
        "letterNumber": 50,
        "finishCondition": "10",
		"isFinish": 0,
        "tags": [
            "테스트1",
            "테스트3",
            "테스트4",
            "테스트5"
        ],
        "createdAt": "2020-01-19T06:37:37.449Z",
        "updatedAt": "2020-01-19T06:37:37.449Z"
    }
}
```

### 아티클 목록 조회
**GET /articles**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| type                 | String  |          | 소팅 타입(`Enum ['view', 'wish', 'finish']`) |  
| memberId             | String  |          | 멤버 아이디                        |  
| start                | Integer |          | paging (default 0)              |
| count                | Integer |          | paging (default 10)             |

- e.g. /articles?type=view&start=0&count=10 // main view
- e.g. /articles?memberId=1&start=0&count=10 // 특정 사용자가 작성한 글 확인

_output_

```
{
    "status": "success",
    "data": {
        "items": [
            {
                "articleId": 2,
                "memberId": 1,
                "title": "테스트 제목",
                "mainText": "테스트 본문 입니다",
				"image": "",
                "wishCount": 0,
                "viewCount": 0,
                "createdAt": "2020-01-19T06:16:25.000Z",
                "updatedAt": "2020-01-19T06:16:25.000Z",
                "deletedAt": null
            },
        ],
        "total": 8,
        "start": 0,
        "count": 10
    }
}
```

### 아티클 상세 조회
**GET /articles/:articleId**

_output_

```
{
    "status": "success",
    "data": {
        "articleId": 1,
        "memberId": 1,
        "title": "테스트 제목",
        "mainText": "테스트 본문 입니다",
		"image": "",
        "letterNumber": 50,
        "finishCondition": 1,
        "isFinish": 0,
        "wishCount": 0,
        "viewCount": 15,
        "createdAt": "2020-01-25T06:20:23.000Z",
        "updatedAt": "2020-01-25T06:20:23.000Z",
        "deletedAt": null
    }
}
```

### 아티클 삭제
**DELETE /articles/:articleId**

### 아티클 좋아요
**POST /articles/:articleId/wish**

_output_

좋아요(추가)

```
{
  "status": "success",
  "data": {
    "created": true
  }
}
```

좋아요 취소(삭제)

```
{
  "status": "success",
  "data": {
    "deleted": true
  }
}
```

## 콘텐츠

### 콘텐츠 생성
**POST /contents**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| articleId            | Integer | `true`   | 아티클 아이디                      |  
| content              | String  | `true`   | 본문                             |
| parentContentId      | Integer | `true`   | 부모 콘텐츠 아이디(최상위 콘텐츠일 경우 0으로 세팅해서 요청) |

```
{
	"articleId": 1,
	"parentContentId": 0,
	"content": "블라블라"
}
```

_output_

```
{
    "status": "success",
    "data": {
        "contentId": 21,
        "articleId": 1,
        "memberId": 1,
        "member": {
            "memberId": 1,
            "loginId": "test2",
            "nickname": "준",
            "loginService": "apple",
            "age": null,
            "gender": null,
            "icon": null,
            "role": "member",
            "disabled": 0,
            "createdAt": "2020-01-25T04:24:04.000Z",
            "updatedAt": "2020-01-25T04:24:04.000Z",
            "deletedAt": null
        },
        "parentContentId": 0,
        "content": "블라블라블라블라블라",
        "createdAt": "2020-01-25T05:20:15.371Z",
        "updatedAt": "2020-01-25T05:20:15.371Z"
    }
}
```

### 콘텐츠 조회
**GET /contents**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| articleId            | Integer | `true`   | 아티클 아이디                      |  
| parentContentId      | Integer | `true`   | 부모 콘텐츠 아이디 (페이지 첫 진입시는 0으로 요청)   |
| start                | Integer |          | paging                          |
| count                | Integer |          | paging                          |

e.g. /contents?parentContentId=0&articleId=1&start=0&count=10

_output_

```
{
    "status": "success",
    "data": {
        "items": [
            {
                "contentId": 5,
                "articleId": 1,
                "memberId": 1,
                "member": {
                    "memberId": 1,
                    "loginId": "test2",
                    "nickname": "",
                    "loginService": "apple",
                    "age": null,
                    "gender": null,
                    "icon": null,
                    "role": "member",
                    "disabled": 0,
                    "createdAt": "2020-01-25T09:10:20.000Z",
                    "updatedAt": "2020-01-25T09:10:20.000Z",
                    "deletedAt": null
                },
                "parentContentId": 2,
                "content": "블라블라블라블라블라",
                "createdAt": "2020-01-25T09:52:49.000Z",
                "updatedAt": "2020-01-25T09:52:49.000Z",
                "deletedAt": null
            }
        ],
        "total": 1,
        "start": 0,
        "count": 10
    }
}
```

### 콘텐츠 수정
**PATCH /contents/:contentId**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| content              | String  | `true`   | 본문                             |

```
{
	"content": "abc"
}
```

_output_

```
{
    "status": "success",
    "data": {
        "contentId": 1,
        "articleId": 1,
        "memberId": 1,
        "member": {
            "memberId": 1,
            "loginId": "test2",
            "nickname": "",
            "loginService": "apple",
            "age": null,
            "gender": null,
            "icon": null,
            "role": "member",
            "disabled": 0,
            "createdAt": "2020-01-25T09:10:20.000Z",
            "updatedAt": "2020-01-25T09:10:20.000Z",
            "deletedAt": null
        },
        "parentContentId": 0,
        "content": "abc",
        "createdAt": "2020-01-25T09:11:38.000Z",
        "updatedAt": "2020-01-25T12:09:03.078Z",
        "deletedAt": null
    }
}
```

### 콘텐츠 삭제
**DELETE /contents/:contentId**

### 콘텐츠 신고
**POST /contents/report**

_input_

| Parameter            | Type    | Required | Description                     |
| -------------------- | ------- | -------- | ------------------------------- |
| articleId            | Integer | `true`   | 아티클 아이디                      |  
| contentId            | Integer | `true`   | 콘텐츠 아이디                      |
| text                 | String  | `true`   | 신고 내용                         |

```
{
	"articleId": 1,
	"contentId": 1,
	"text": "신고합니다."
}
```

_output_ : empty