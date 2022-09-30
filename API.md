팔도게임즈 내부에서 활용한 API 목록입니다.
외부 API는 사용되지 않았습니다.

# GET Method

[User Table]

- /api/user : 전체 유저를 불러오는 API
- /api/user/id/${id} : id로 유저를 찾는 API
- /api/user/email/${email} : email로 유저를 찾는 API

[Game Table]

- /api/game/${userId} : 유저 id로 해당 유저가 가진 game table을 가져오는 API

[Community Table]

- /api/community : 전체 게시글을 불러오는 API

# POST Method

[Game Table]

- /api/game : 유저 id로 game 테이블을 생성하는 API

[Community Table]

- /api/community : 유저 id를 editor로 커뮤니티 게시글을 생성하는 API

# PATCH Method

[User Table]

- /api/user : 유저 id로 해당 유저의 자기소개(aboutMe)를 수정하는 API

[Game Table]

- /api/game : 유저 id로 해당 유저의 게임 포인트(totalPoint)를 수정하는 API

[Community Table]

- /api/community : editor가 쓴 글을 수정하는 API

# DELETE Method

[Community Table]

- /api/community : editor가 쓴 글을 삭제하는 API
