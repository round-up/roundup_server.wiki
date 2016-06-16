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
    - email (pk) : String
    - password : String 
    - user_name : String
    - user_birth : String (yyyy-MM-dd)
    - user_gender : boolean
    - user_phone_number(false) : String
    - user_profile_image(false) : String
    - user_cover(false) : String

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|User create|POST|http://url:8000/api_v1/user/|see the data fields|
|User After creation..|POST, GET, DELETE|http://url:8000/api_v1/user/(email)/| get: get information, post: update information, delete: delete user information|
|User Password Check|GET|http://url:8000/api_v1/user/check/| datafields : (email, password), return example : {"result": true}|

#### Group

- false : required false
- Data Fields : 
	- id (pk)
    - group_leader_email (fk, User)
    - group_belong
    - group_name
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
|Get Group Detail | GET | http://url:8000/api_v1/group/(pk)/||
|Update Group Information| PUT | http://url:8000/api_v1/group/(pk)/||
|Delete Group Information| DELETE | http://url:8000/api_v1/group/(pk)/||
|get group list by user|  POST | http://url:8000/api_v1/user/group/(email)/ ||


### Group User

- 그룹에 가입된 유저 정보
- fields :
	- id (pk)	
	- group_id
	- email
	- group_user_level
	- group_gisoo

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|join user to group|POST|http://url:8000/api_v1/group_user/||
|list of users |GET| http://url:8000/api_v1/group_user/||
|get one group user detail| GET | http://url:8000/api_v1/group_user/(pk)/||
|update group user info| PUT | http://url:8000/api_v1/group_user/(pk)/||
|delete group user | DELETE | http://url:8000/api_v1/group_user/(pk)/||


### Group User Level

- 그룹원들의 직책 관련
- fields :
	- id (pk)
	- group_id
	- level_title
	- objects
	
|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|get all user level in the group| GET | HOME/group_user_level/ | |
|create new group user level | POST | HOME/group_user_level/ ||
|update group user level | PUT | HOME/group_user_level/(pk)||
|delete group user level | DELETE | HOME/group_user_level/(pk) ||


### Feed

- fields :
	- id (pk)
	- group_id
	- email
	- feed_type
	- feed_title (
