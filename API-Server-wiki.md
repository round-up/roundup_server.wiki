Welcome to the roundup_server wiki!

### API Server call wiki

---

#### Defaults
- image processing 
 - Use Base64 Encoding, server only saved the image data as encoded string

- default url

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
    - email (pk)
    - password
    - user_name
    - user_birth
    - user_gender
    - user_phone_number(false)
    - user_profile_image(false)
    - user_cover(false)

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|User create|POST|http://url:8000/api_v1/user/|see the data fields|
|User After creation..|POST, GET, DELETE|http://url:8000/api_v1/user/(email)/| get: get information, post: update information, delete: delete user information|
|User Password Check|GET|http://url:8000/api_v1/user/check/| datafields : (email, password), return example : {"result": true}|

#### Group

- false : required false
- Data Fields : 
    - group_leader_email (fk, User)
    - group_belong
    - group_category (blank)
    - group_name
    - group_description (blank)
    - group_start_date
    - group_place
    - group_description (blank)
    - group_category (blank)
    - group_logo (false)
    - group_cover (false)
    - group_recruit_state

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|Add new group| POST | http://url:8000/api_v1/group/ | see the data fields |