Welcome to the blog_api wiki!

# blog_api 
url: http://192.168.1.101:8888/blogserver

## 1 users 
### base_path: /users

### 1.1 login
- url: /login
- request_method: post
- request_headers:  
```
Content-Type:application/json
```
- request:
```
{
  "userName": "xxx",
  "password": "xxx"
}
```
- reponse:
```
{
  "data": {
    "accessToken": "xxx",
    "createdBy": "sys",
    "createdDate": "2015-01-01 01:01:01",
    "email": "xxx@xx.com",
    "id": 1,
    "role": "admin",
    "updatedBy": "sys",
    "updatedDate": "2015-01-01 01:01:01",
    "userName": "1234567",
    "version": 1
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 1.2 logout
- url: /logout
- request_method: get
- request_headers:
```
accessToken:xxx
```
- reponse:
```
{
  "data": "ok",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 1.3 reg
- url: /reg
- request_method: post
- request_headers: 
```
Content-Type:application/json
```
- request:
```
{
  "userName": "xxx",
  "cryptedPassword": "xxx",
  "email": "xxx@xx.com"
}
```
- reponse:
```
{
  "data": "ok",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 1.4 current
- url: /current
- request_method: get
- request_headers:
```
accessToken:xxx
```
- reponse:
```
{
  "data": {
    "id": 1,
    "userName": "1234567",
    ...
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

## 2 posts 
### base_path: /posts

### 2.1 create
- url:
- request_method: post
- request_headers:  
```
accessToken:xxx
Content-Type:application/json
```
- request:
```
{
  "title": "blog title",
  "content": "***support markdown***",
  "tags": "tag1,tag2...",
  "isPrivate": "true/false"
}
```
- reponse:
```
{
  "data": "ok",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 2.2 queryById
- url: /{id}
- request_method: get
- request_headers:
```
accessToken:xxx (only when this post is private)
```
- reponse:
```
{
  "data": {
    "content": "***support markdown***",
    "createdBy": "xxx@xx.com",
    "createdDate": "2015-01-01 01:01:01",
    "id": 1,
    "isPrivate": false,
    "tagList": [
      {
        "id": 1,
        "name": "tag1"
      }
    ],
    "title": "blog title",
    "updatedBy": "xxx@xx.com",
    "updatedDate": "2015-01-01 01:01:01",
    "userId": 1,
    "version": 1,
    "viewCount": 0
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 2.3 queryAll
- url: /all?page=1&limit=10
- request_method: get
- reponse:
```
{
  "data": {
    "pageInfo": {
      "endRow": 10,
      "firstPage": true,
      "hasNextPage": true,
      "hasPrePage": false,
      "lastPage": false,
      "limit": 10,
      "nextPage": 2,
      "offset": 0,
      "page": 1,
      "prePage": 1,
      "slider": [
        1,
        2
      ],
      "startRow": 1,
      "totalCount": 20,
      "totalPages": 2
    },
    "popularTags": [
      {
        "id": 1,
        "name": "tag1",
        "num": 10
      },
      {...},
      {...},
      {...},
      {...}
    ],
    "posts": [...10]
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 2.4 queryMyBlogs
- url: /my?page=1&limit=10
- request_method: get
- request_headers:
```
accessToken:xxx
```
- reponse:
```
{
  "data": {
    "pageInfo": {...},
    "posts": [...10]
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 2.5 update
- url: /{id}
- request_method: put
- request_headers:
```
accessToken:xxx
Content-Type:application/json
```
- request:
```
{
  "title": "blog title",
  "content": "***support markdown***",
  "tags": "tag1,tag2...",
  "isPrivate": "true/false"
}
```
- reponse:
```
{
  "data": "ok",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 2.6 delete
- url: /{id}
- request_method: delete
- request_headers:
```
accessToken:xxx
Content-Type:application/json
```
- reponse:
```
{
  "data": "ok",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

## 3 markdown
### base_path: /md

### 3.1 queryById
- url: /{id}
- request_method: get
- request_headers:
```
accessToken:xxx (only when this post is private)
```
- reponse:
```
{
  "data": {
    "content": "<p><strong><em>support markdown</em></strong></p>\n",
    "id": 1,
    ...
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

### 3.2 preview
- url: /preview
- request_method: post
- request_headers:
```
Content-Type:application/json
```
- request:
```
{
  "txt": "***support markdown***"
}
```
- reponse:
```
{
  "data": "<p><strong><em>support markdown</em></strong></p>\n",
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```

## 4 search
### base_path: /search

### 4.1 search
- url: /my?page=1&limit=10&q=xxx&by=title (by=title/content/tag)
- request_method: get
- reponse:
```
{
  "data": {
    "pageInfo": {...},
    "posts": [...10]
  },
  "now": "2015-01-01 01:01:01",
  "responseCode": 0
}
```