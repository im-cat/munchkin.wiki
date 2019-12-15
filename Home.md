## MUNCHKIN API

### HOST
* dev: http://localhost:9000

## Index

* 아티클(Article)
* 멤버(Member)

### 아티클

#### 아티클 생성
**POST /articles**

input
* memberId (`Number`): 사용자 Id (임시적으로 필요해요. 곧 Member 관련 로직 업데이트하면 뺄 수 있습니다)
* title (`String`): 제목
* mainText (`String`): 본문
* letterNumber (`Number`): 글자 수 조건 (optional > default 50)
* finishCondition (`Number`): 글 완료 조건 (optional > default 50)
* tags (`Array`): 해시태그 (5개 이하)

```
{
	"memberId": 1,
	"title": "테스트 제목",
	"mainText": "테스트 본문 입니다",
	"letterNumber": 50,
	"finishCondition": 10,
	"tags": ["테스트1", "테스트2", "테스트3", "테스트4", "테스트5"]
}
```

output
```
{
    "status": "success",
    "data": {
        "articleId": 1,
        "memberId": 1,
        "title": "테스트 제목",
        "mainText": "테스트 본문 입니다",
        "letterNumber": 50,
        "finishCondition": 10,
        "updatedAt": "2019-12-15T04:12:43.800Z",
        "createdAt": "2019-12-15T04:12:43.800Z"
    }
}
```
