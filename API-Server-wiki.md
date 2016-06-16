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

---

#### User Related
- false : required false
- Data Fields : 
    - email (pk) : String
    - password : String 
    - user_name : String
    - user_birth : String (yyyy-MM-dd)
    - user_gender : boolean (True : man, False : woman)
    - user_phone_number(false) : String
    - user_profile_image(false) : String
    - user_cover(false) : String

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|User create|POST|http://url:8000/api_v1/user/|see the data fields|
|User After creation..|POST, GET, DELETE|http://url:8000/api_v1/user/(email)/| get: get information, post: update information, delete: delete user information|
|User Password Check|GET|http://url:8000/api_v1/user/check/| datafields : (email, password), return example : {"result": true}|

---

#### Group

- false : required false
- Data Fields : 
	- id (pk) (int)
	- group_leader_email (fk, User) (String)
	- group_belong (String)
	- group_name (String)
	- group_start_date (String) (yyyy-MM-dd)
	- group_place (String)
	- group_description (blank) (String)
	- group_category (blank) (String)
	- group_logo (false) (String)
	- group_cover (false) (String)
	- group_recruit_state (boolean)

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|Add new group| POST | http://url:8000/api_v1/group/ | see the data fields |
|Get Group Detail | GET | http://url:8000/api_v1/group/(pk)/||
|Update Group Information| PUT | http://url:8000/api_v1/group/(pk)/||
|Delete Group Information| DELETE | http://url:8000/api_v1/group/(pk)/||
|get group list by user|  POST | http://url:8000/api_v1/user/group/(email)/ ||


---

### Group User

- 그룹에 가입된 유저 정보
- fields :
	- id (pk)	(int)
	- group_id (int)
	- email (String)
	- group_user_level (int)
	- group_gisoo (int)

|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|join user to group|POST|http://url:8000/api_v1/group_user/||
|list of users |GET| http://url:8000/api_v1/group_user/||
|get one group user detail| GET | http://url:8000/api_v1/group_user/(pk)/||
|update group user info| PUT | http://url:8000/api_v1/group_user/(pk)/||
|delete group user | DELETE | http://url:8000/api_v1/group_user/(pk)/||


---

### Group User Level

- 그룹원들의 직책 관련
- fields :
	- id (pk) (int)
	- group_id (int)
	- level_title (String)
	
|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|get all user level in the group| GET | HOME/group_user_level/ | |
|create new group user level | POST | HOME/group_user_level/ ||
|update group user level | PUT | HOME/group_user_level/(pk)/||
|delete group user level | DELETE | HOME/group_user_level/(pk)/||

---

### Feed

- fields :
	- id (pk) (int)
	- group_id (int)
	- email (String)
	- feed_type (String) (session or normal)
	- feed_title (String)
	- feed_date (String) (yyyy-MM-dd HH:mm:ss)
	- feed_content (String)
	- feed_access_modifier (int)
	- feed_tags (String)
	- externals (image_list, comment_list, like_list : list type) (field는 아래 Feed Externals 참조)
- create new feed에 이미지 추가시 'image_list' 필드에 리스트 형식으로 데이터 삽입
	
|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|Create new feed|POST|HOME/group_feed/||
|Update feed|PUT|HOME/group_feed/(pk)/||
|Delete feed|DELETE|HOME/group_feed/(pk)/||
|Get Home Feeds|GET|HOME/home_feed/|request field = email|

- Home Feed Structure : 
	- {'normal':[list of normal feeds], 'session': [list of session feeds]}

---

### Feed Externals

- Feed Comment
	- fields :
		- id (pk) (int)
		- feed_id (int)
		- email (String)
		- comment_title (String)
		- comment_content (String)
		- comment_date (Stirng) (yyyy-MM-dd HH:mm:ss)
		
|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|Add comment|POST|HOME/feed_comment/||
|Get comments of the feed|GET|HOME/feed_comment/||
|Update comment|PUT|HOME/feed_comment/(pk)/||
|Delete comment|DELETE|HOME/feed_comment/(pk)/||

- Feed Like
	- fields :
		- id (pk) (int)
		- feed_id (int)
		- email (String)
		- like_date (String) (yyyy-MM-dd HH:mm:ss)


|content|request type| url structure|details|
|:-----:|:----------:|:-----------:|:-----------:|
|Add like|POST|HOME/feed_like/||
|Get Like Count|GET|HOME/feed_like/||
|Get Likes by Feed Id|GET|HOME/feed_like/(feed_id)/||
|Delete Like|DELETE|HOME/feed_like/(pk)/||

- Feed Image
	- fields:
		- id (pk) (int)
		- feed_id (int)
		- feed_image (String) 
