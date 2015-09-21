# blog_api 
url: http://localhost:8888/blogserver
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
- request:{userName:'',password:''}
- reponse:{'OK'}

}

### 1.3 reg
- url:/logout
- request_method:post
- request:user:{userName:'',email:'',cryptedPassword:'',role:'',accessToken:''} 
- reponse:{}

### 1.4 current
- url:/current
- request_method:get
- request:{}
- reponse:{userName:'',email:'',cryptedPassword:'',role:'',accessToken:''} 

## 2 posts 
base_path: /posts

### 2.1 create
- url:
- request_method:post
- request:{post:{title:'',content:''}}
- reponse:{'ok'}

### 2.2 querryAll
- url:/all
- request_method:get
- request:{page:1,limit:10}
- reponse:{posts:[{title:'',content:'',userId:'',viewCount:''},{}...],pageInfo:{limit:'',page:'',totalCount:''}}

### 2.3 queryById
- url:/{id}
- request_method:get
- request:{id:1}
- reponse:{title:'',content:'',userId:'',viewCount:''}

### 2.4 update
- url:/{id}
- request_method:put
- request:{id:1,post:{title:'',content:''}}
- reponse:{'ok'}

### 2.5 delete
- url:/{id}
- request_method:delete
- request:{id:1}
- reponse:{'ok'}
