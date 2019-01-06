# API ENDPOINTS
The aim of this text showing readers to our api endpoints. When you enter these urls you will see a nice interface that helps you to understand what to send, which fields are necessary or which fields are optional. Therefore we didn't explicitly explain request and response format in this text. There are complex filtering APIs in our backend. They allow so many different query types so it isn't feasible to write all of them here. We strongly recommend to use backend interface to see full functionality. We added some screenshots from our backend interface below.<br/>
In order to use most of the functionalities you must be log in to system and use the token. You can use it easily with a chrome extension whose name is ModHeader. <br/><br/>
![](https://github.com/bounswe/bounswe2018group10/blob/develop/resources/user.png)
![](https://github.com/bounswe/bounswe2018group10/blob/develop/resources/project.png)
![](https://github.com/bounswe/bounswe2018group10/blob/develop/resources/filtering.png)
## USER
### REGISTER
`GET /api/v1/user/register/` <br/>
`GET /api/v1/user/register/<id>/` <br/>
`POST /api/v1/user/register/` <br/>
`PUT /api/v1/user/register/<id>/` <br/>
`PATCH /api/v1/user/register/<id>/` <br/>
`DELETE /api/v1/user/register/<id>/` <br/>
`GET /api/v1/user/register/?search=<search text>` <br/>
### LOGIN
`POST /api/v1/user/login/` <br/>
### PROFILE
`GET /api/v1/user/profile/` <br/>
`GET /api/v1/user/profile/<id>/` <br/>
`POST /api/v1/user/profile/` <br/>
`PUT /api/v1/user/profile/<id>/` <br/>
`PATCH /api/v1/user/profile/<id>/` <br/>
`DELETE /api/v1/user/profile/<id>/` <br/>
`GET /api/v1/user/profile/?search=<search text>` <br/>
### FREELANCER PROFILE
`GET /api/v1/user/freelancerprofile/` <br/>
`GET /api/v1/user/freelancerprofile/<id>/` <br/>
`POST /api/v1/user/freelancerprofile/` <br/>
`PUT /api/v1/user/freelancerprofile/<id>/` <br/>
`PATCH /api/v1/user/freelancerprofile/<id>/` <br/>
`DELETE /api/v1/user/freelancerprofile/<id>/` <br/>
`GET /api/v1/user/freelancerprofile/?search=<search text>` <br/>
### CLIENT PROFILE
`GET /api/v1/user/clientprofile/` <br/>
`GET /api/v1/user/clientprofile/<id>/` <br/>
`POST /api/v1/user/clientprofile/` <br/>
`PUT /api/v1/user/clientprofile/<id>/` <br/>
`PATCH /api/v1/user/clientprofile/<id>/` <br/>
`DELETE /api/v1/user/clientprofile/<id>/` <br/>
`GET /api/v1/user/clientprofile/?search=<search text>` <br/>
## PROJECT
### PROJECT CREATE
`GET /api/v1/project/create/` <br/>
`GET /api/v1/project/create/<id>/` <br/>
`POST /api/v1/project/create/` <br/>
`PUT /api/v1/project/create/<id>/` <br/>
`PATCH /api/v1/project/create/<id>/` <br/>
`DELETE /api/v1/project/create/<id>/` <br/>
`GET /api/v1/project/create/?search=<search text>` <br/>
### TAG
`GET /api/v1/project/tag/` <br/>
`GET /api/v1/project/tag/<id>/` <br/>
`POST /api/v1/project/tag/` <br/>
`PUT /api/v1/project/tag/<id>/` <br/>
`PATCH /api/v1/project/tag/<id>/` <br/>
`DELETE /api/v1/project/tag/<id>/` <br/>
`GET /api/v1/project/tag/?search=<search text>` <br/>
### CATEGORY
`GET /api/v1/project/category/` <br/>
`GET /api/v1/project/category/<id>/` <br/>
`POST /api/v1/project/category/` <br/>
`PUT /api/v1/project/category/<id>/` <br/>
`PATCH /api/v1/project/category/<id>/` <br/>
`DELETE /api/v1/project/category/<id>/` <br/>
`GET /api/v1/project/category/?search=<search text>` <br/>
### BID
`GET /api/v1/project/bid/` <br/>
`GET /api/v1/project/bid/<id>/` <br/>
`POST /api/v1/project/bid/` <br/>
`PUT /api/v1/project/bid/<id>/` <br/>
`PATCH /api/v1/project/bid/<id>/` <br/>
`DELETE /api/v1/project/bid/<id>/` <br/>
`GET /api/v1/project/bid/?search=<search text>` <br/>
### MILESTONE
`GET /api/v1/project/milestone/` <br/>
`GET /api/v1/project/milestone/<id>/` <br/>
`POST /api/v1/project/milestone/` <br/>
`PUT /api/v1/project/milestone/<id>/` <br/>
`PATCH /api/v1/project/milestone/<id>/` <br/>
`DELETE /api/v1/project/milestone/<id>/` <br/>
`GET /api/v1/project/milestone/?search=<search text>` <br/>
## COMMENT
### FREELANCER
`GET /api/v1/comment/freelancer/` <br/>
`GET /api/v1/comment/freelancer/<id>/` <br/>
`POST /api/v1/comment/freelancer/` <br/>
`PUT /api/v1/comment/freelancer/<id>/` <br/>
`PATCH /api/v1/comment/freelancer/<id>/` <br/>
`DELETE /api/v1/comment/freelancer/<id>/` <br/>
`GET /api/v1/comment/freelancer/?search=<search text>` <br/>
### CLIENT
`GET /api/v1/comment/client/` <br/>
`GET /api/v1/comment/client/<id>/` <br/>
`POST /api/v1/comment/client/` <br/>
`PUT /api/v1/comment/client/<id>/` <br/>
`PATCH /api/v1/comment/client/<id>/` <br/>
`DELETE /api/v1/comment/client/<id>/` <br/>
`GET /api/v1/comment/client/?search=<search text>` <br/>
## ACCEPTED PROJECT
### CREATE
`GET /api/v1/acceptedproject/create/` <br/>
`GET /api/v1/acceptedproject/create/<id>/` <br/>
`POST /api/v1/acceptedproject/create/` <br/>
`PUT /api/v1/acceptedproject/create/<id>/` <br/>
`PATCH /api/v1/acceptedproject/create/<id>/` <br/>
`DELETE /api/v1/acceptedproject/create/<id>/` <br/>
### MILESTONE
`GET /api/v1/acceptedproject/milestone/` <br/>
`GET /api/v1/acceptedproject/milestone/<id>/` <br/>
`POST /api/v1/acceptedproject/milestone/` <br/>
`PUT /api/v1/acceptedproject/milestone/<id>/` <br/>
`PATCH /api/v1/acceptedproject/milestone/<id>/` <br/>
`DELETE /api/v1/acceptedproject/milestone/<id>/` <br/>
`GET /api/v1/acceptedproject/milestone/?search=<search text>` <br/>
### ACCEPT
`POST /api/v1/acceptedproject/accept/` <br/>
## PAYMENT
### WALLET
`GET /api/v1/payment/wallet/` <br/>
`GET /api/v1/payment/wallet/<id>/` <br/>
`POST /api/v1/payment/wallet/` <br/>
`PUT /api/v1/payment/wallet/<id>/` <br/>
`PATCH /api/v1/payment/wallet/<id>/` <br/>
`DELETE /api/v1/payment/wallet/<id>/` <br/>
`GET /api/v1/payment/wallet/?search=<search text>` <br/>
### TRANSACTION
`POST /api/v1/payment/transaction/` <br/>
## ANNOTATION
### TEXT ANNOTATION
`GET /api/v1/annotation/textannotation/` <br/>
`GET /api/v1/annotation/textannotation/<id>/` <br/>
`POST /api/v1/annotation/textannotation/` <br/>
`PUT /api/v1/annotation/textannotation/<id>/` <br/>
`PATCH /api/v1/annotation/textannotation/<id>/` <br/>
`DELETE /api/v1/annotation/textannotation/<id>/` <br/>
### IMAGE ANNOTATION
`GET /api/v1/annotation/imageannotation/` <br/>
`GET /api/v1/annotation/imageannotation/<id>/` <br/>
`POST /api/v1/annotation/imageannotation/` <br/>
`PUT /api/v1/annotation/imageannotation/<id>/` <br/>
`PATCH /api/v1/annotation/imageannotation/<id>/` <br/>
`DELETE /api/v1/annotation/imageannotation/<id>/` <br/>
## UPLOAD
### IMAGE
`GET /api/v1/upload/image/` <br/>
`GET /api/v1/upload/image/<id>/` <br/>
`POST /api/v1/upload/image/` <br/>
`PUT /api/v1/upload/image/<id>/` <br/>
`PATCH /api/v1/upload/image/<id>/` <br/>
`DELETE /api/v1/upload/image/<id>/` <br/>
## RECOMMEND
### DASHBOARD
`GET /api/v1/recommend/dashboard/` <br/>
`GET /api/v1/recommend/dashboard/<id>/` <br/>