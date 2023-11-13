새로 학습한 내용들을 기록해보자 🔥 

* example <br>
example description

* querydsl fetch <br>
fetch() :  리스트로 결과를 반환하는 방법입니다. (만약에 데이터가 없으면 빈 리스트를 반환해줍니다.) <br>
fetchOne() : 단건을 조회할 때 사용하는 방법인데요. (결과가 없을때는 null 을 반환하고 결과가 둘 이상일 경우에는 NonUniqueResultException을 던집니다.) <br>
 --> select count() 와 함께 사용하면 Long type으로 반환되어 null 허용처리 됨 <br>
fetchFirst() : 처음의 한건을 쿼리해서 가져오고 싶을때 사용하고요. <br>
 --> select count() 와 함께 사용하면 long type으로 반환되어 0으로 return 함 <br>
ref: https://devocean.sk.com/blog/techBoardDetail.do?ID=163915