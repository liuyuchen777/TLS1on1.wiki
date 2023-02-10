# Summary

TLS1on1的核心功能是看到别人的简历，如果有自己想要了解的经历，可以开启聊天或咨询。Profile System兼容用户登陆自己的简历以及展示别人的简历。

用户可以选择自己的身份为老师、学生、老师和学生。老师的简历将被展示出来，学生则不会。

Profile中除了包含最基本的生日、账号识别ID(Auth0 user id)等之外，还包含了数组形式的教育经历、经历、技能等。

# Database Schema

```javascript
UserProfile {
	"_id": "integer" (serial primary key), # in MongoDB is _id
	"accountID": "string" (not null),
	"dateOfBrith": "datetime",
	"gender": "boolean",
	"email": "string",
	"selfIntro": "string",
	"skills": "array<Skill>",
	"institutions": "array<Institution>",
	"experience": "array<Experience>",
        "role": "array<Role>",
        "iconURL": "string"
}

Skill {
	"name": "string",
}

Institution {
	"title": "string",
	"degree": "Degree",
	"startDate": "datetime",
	"endDate": "datetime",
	"description": "string",
	"GPA": "float",
	"visibility": "boolean"
}

Experience {
	"title": "string",
	"location": "string",
	"type": "ExperienceType",
	"startDate": "datetime",
	"endDate": "datetime",
	"description": "string",
	"position": "string",
	"visibility": "boolean"
}

ExperienceType {
	0: "RESEARCH",
	1: "INTERNSHIP",
	2: "FULL_TIME",
	3: "VOLUNTEER",
	99: "OTHER"
}

Degree {
	0: "UNDERGRADUATE",
	1: "MASTER",
	2: "PHD",
	3: "EXCHANGE_STUDENT",
	4: "SUMMER_PROGRAM",
 　　　　99: "OTHER"
}

Role {
	0: "ADMIN",
	1: "STUDENT",
	2: "TEACHER",
}
```

## Comments:

- `ad_account` → 我们后面会用一个叫[[Auth0](https://auth0.com/)](https://auth0.com/)的认证服务，这个服务会返回给我们一个identifier来识别用户，到时候就用这个字段
- `gender` type from char to boolean
- `self_intro` to `selfIntro` → 保持命名统一为驼峰
- `company` to `Experience` : 可以把经验分类，全职、实习、研究、项目等等
- 文档数据库可以包含数组，所以不需要xxx_map了
- 我们之后会用对象存储存储用户的头像，`iconURL`这个字段是对象存储对应的URL

# RESTful API

Prefix: `/api/v1/`

Role: `admin`, `teacher`, `student`

详情见Postman