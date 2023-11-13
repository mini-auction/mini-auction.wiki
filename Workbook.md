새로 학습한 내용들을 기록해보자 🔥 

* example <br>
example description

* **QueryDsl fetch** <br>
fetch() :  리스트로 결과를 반환하는 방법입니다. (만약에 데이터가 없으면 빈 리스트를 반환해줍니다.) <br>
fetchOne() : 단건을 조회할 때 사용하는 방법인데요. (결과가 없을때는 null 을 반환하고 결과가 둘 이상일 경우에는 NonUniqueResultException을 던집니다.) <br>
 --> select count() 와 함께 사용하면 Long type으로 반환되어 null 허용처리 됨 <br>
fetchFirst() : 처음의 한건을 쿼리해서 가져오고 싶을때 사용하고요. <br>
 --> select count() 와 함께 사용하면 long type으로 반환되어 0으로 return 함 <br>
ref: https://devocean.sk.com/blog/techBoardDetail.do?ID=163915

* **Hibernate Naming Strategy** <br>
  * CamelCaseToUnderscoresNamingStrategy <br>
Spring Boot의 기본 네이밍 전략. 카멜케이스로 된 문자열을 소문자로 구성된 스네이크 케이스로 변경한다. <br>
(spring 2.6.0 이전에는 SpringPhysicalNamingStrategy 로 존재하였다. 2.6.0 이후에는 Deprecated.)
  * PhysicalNamingStrategyStandardImpl <br>
  물리적 네이밍 전략. 물리적인 데이터베이스 객체(테이블, 컬럼 등)의 이름을 결정하는 전략.<br>
   이 전략을 논리적 네이밍 전략으로 설정할 경우 code 에 작업한 텍스트 그대로 DB에 반영된다. <br>
  <img width="459" alt="image" src="https://github.com/mini-auction/mini-auction/assets/95898434/cfadf88f-1c00-499c-8e18-f987dfeb084f"><br>
  * ImplicitNamingStrategyJpaCompliantImpl <br>
  논리적 네이밍 전략. Hibernate가 엔터티 클래스의 필드 및 메서드 이름에서 데이터베이스 객체의 이름을 유추하는 전략이라고 할 수 있다.<br>
  이 네이밍 전략은 JPA 명명 규칙을 따른다. 카멜 케이스와 스네이크 케이스 간의 변환을 지원하고, 이 전략을 논리적 네이밍 전략으로 설정할 경우 기본적으로 스네이크 케이스로 변환하여 DB에 반영된다. <br>
<img width="467" alt="image" src="https://github.com/mini-auction/mini-auction/assets/95898434/04168646-25d0-4aae-95be-be554069eb60"> <br>
  * ImprovedNamingStrategy <br>
Hibernate 4.x에서 사용되던 전략으로, 카멜 케이스를 스네이크 케이스로 변환하고, 그 외에도 다양한 규칙을 적용합니다. <br>
  * 네이밍 전략 적용 방법.
    * propertise / yml <br>
     물리적 전략 설정 <br>
`spring.jpa.hibernate.naming.physical-strategy=패키지경로.파일명` <br>
     논리적 전략 설정 <br>
      `spring.jpa.hibernate.naming.implicit-strategy=패키지경로.파일명`

      