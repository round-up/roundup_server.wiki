Welcome to the roundup_server wiki!

### API Server call wiki

---

#### Defaults

|content|request type|url structure|
|:-----:|:----------:|:-----------:|
|Get all list|GET|http://url:8000/api_v1/[name]|
|Get One|GET|http://url:8000/api_v1/[name]/[id]|
|Delete One|DELETE|http://url:8000/api_v1/[name]/[id]|
|Update One|PUT|http://url:8000/api_v1/[name]/[id]|
|Insert One|POST|http://url:8000/api_v1/[name]|

#### User Related
- false : required false
- Data Fields : 
    - email
    - password
    - user_name
    - user_birth
    - user_gender
    - user_phone_number(false)
    - user_profile_image(false)
    - user_cover(false)

|content|request type| url structure|data fields or details|
|:-----:|:----------:|:-----------:|:-----------:|
|User create|POST|http://url:8000/api_v1/user/|see the data fields|
|User After creation..|POST, GET, DELETE|http://url:8000/api_v1/user/(email)/| get: get information, post: update information, delete: delete user information|
|User Password Check|GET|http://url:8000/api_v1/user/check/| datafields : (email, password), return example : {"result": true}|