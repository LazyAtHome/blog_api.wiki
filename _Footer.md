# blog_api 
url: http://localhost:8888/blogserver
## 1users 
base_path: /users
### 1.1 login
- url:/login
- request_method:post
- request:{userName,password} 
- reponse:user:{userName:'',email:'',cryptedPassword:'',role:'',accessToken:''} 

### 1.2 logout
url:/logout
request_method:get
request:{userName:'',password:''}
reponse:

}

### 1.3 reg
url:/logout
request_method:post
request:{userName,password}
reponse:{}

### 1.4 current
url:/current
request_method:get
request:{userName,password}
reponse:{}

##posts 
base_path: /posts

### 1.1 current
url:/current
request_method:get
request:{userName,password}
reponse:{}

