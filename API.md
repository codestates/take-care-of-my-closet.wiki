1. 로그인 요청
 메소드 - post
 
 body: {
     userid: 아이디
     password: 패스워드
     } 
     
응답

200: OK

{
    "id": PK,
    "nickname": "nickname",
    "user_image": "./image/dafault_profile.jpg", // default image
}


401: Unauthorized

{ "Invalid user or Wrong password" }
    
    

500: Internal Server Error

err

    
2. 회원가입 요청
메소드 - post

body: {

    userid: 아이디
    password: 비밀번호
    nickname: 닉네임
    src: 이미지
    "updatedAt": "created time",
        "createdAt": "updated time"
    }
    
    
응답 

200: OK

{success!}


201: Created

{

    userid: 아이디
    password: 비밀번호
    nickname: 닉네임
    src: 이미지
    "updatedAt": "created time",
        "createdAt": "updated time"
    }
    
409: Conflict

{ "이미 존재하는 회원 정보입니다." }

500: Internal Server Error

err
    
3. 로그아웃 요청

메소드 - post

응답 
200: OK

{ "successfully signed out!" }

400: Bad Request

{ "you're currently not logined" }

500: Internal Server Error

err

3. 게시글 업로드 요청

메소드 : post

body{
    login_id: 로그인 아이디
    title : 타이틀
    image: 이미지
    contents: 내
}

응답

201 Created

{석세스}

403 Forbidden

{로그인을 먼저 하십쇼}

500: Internal Server Error

err


4. 내가 쓴 글 리스트 요청

메소드: get

{header : {accessToken: 값 } }

200: OK

{
data: [{post}, {post}, {post}]
}

404: notFound

{    "작성하신 게시글이 없습니다."    }


500: Internal Server Error

err

5. 유저 정보 요청

메소드: get

{header : {accessToken: 값 } }

200: OK

{
    "id": PK,
    "login_id": "loginid",
    "user_image": "./image/dafault_profile.jpg", // default image
    "nickname" : "nickname"
    "createdAt": "created time",
    "updatedAt": "updated time"
}


404: Not Found

{    "존재하지 않는 유저입니다."    }

500: Internal Server Error

err

6. 유저 정보 수정

메소드 : post

body: {
    loginid: 로그인 아이디
    nickname: 닉네임
    password : 비밀번호
    user_image: 이미지
    }

응답

200: OK

body: {
    loginid: 로그인 아이디
    nickname: 닉네임
    user_image: 이미지
    }


400: Bad Request

{ 수정에 실패 하였습니다. }

500: Internal Server Error

err