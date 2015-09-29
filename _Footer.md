# blog_api 
url: http://192.168.1.101:8888/blogserver

## 1 users 
base_path: /users

### 1.1 login
- url:/login
- request_method:post
- request:{userName:'',password:''} 
- reponse:user:{userName:'',email:'',cryptedPassword:'',role:'',accessToken:''} 

### 1.2 logout
- url:/logout
- request_method:get
- request_header:accessToken
- request:{}
- reponse:{'ok'}

### 1.3 reg
- url:/reg
- request_method:post
- request:user:{userName:'',email:'',cryptedPassword:''} 
- reponse:{'ok'}

### 1.4 current
- url:/current
- request_method:get
- request_header:accessToken
- request:{}
- reponse:{userName:'',email:'',cryptedPassword:'',role:'',accessToken:''} 

## 2 posts 
base_path: /posts

### 2.1 create
- url:
- request_method:post
- request_header:accessToken
- request:{title:'',content:''} or {title:'',content:'',isPrivate:'true/false'}
- reponse:{'ok'}

### 2.2 queryAll
- url:/all
- request_method:get
- request:{page:1,limit:10}
- reponse:{posts:[{title:'',content:'',userId:'',viewCount:''},{}...],pageInfo:{limit:'',page:'',totalCount:''}}

### 2.3 queryByUserId
- url:/my
- request_method:get
- request_header:accessToken
- request:{page:1,limit:10}
- reponse:{posts:[{title:'',content:'',userId:'',viewCount:''},{}...],pageInfo:{limit:'',page:'',totalCount:''}}

### 2.4 queryById
- url:/{id}
- request_method:get
- request_header:accessToken (only when this post is private)
- request:{}
- reponse:{title:'',content:'',userId:'',viewCount:''}

### 2.5 update
- url:/{id}
- request_method:put
- request_header:accessToken
- request:{title:'',content:''} or {isPrivate:'true/false'}
- reponse:{'ok'}

### 2.6 delete
- url:/{id}
- request_method:delete
- request_header:accessToken
- request:{}
- reponse:{'ok'}
