# 연관관계 매핑에 대한 고민 

#### 기존의 Friend Entity
```java
public class Friend {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    private Member applicantId; // 신청인 Id
 
    @ManyToOne
    private Member respondentId; // 피신청인 Id
    
    ...
}

public class Member {
    // 생략

    @OneToMany(mappedBy = "applicant", cascade = CascadeType.ALL)
    private List<Friend> sentFriendRequests = new ArrayList<>();

    @OneToMany(mappedBy = "respondent", cascade = CascadeType.ALL)
    private List<Friend> receivedFriendRequests = new ArrayList<>();
    
    // ...
}
```

애플리케이션에서는 친구 신청, 수락, 거절, 조회 등등 여러 친구와 관련된 기능들이 존재한다. 그래서 처음에 Friend 엔티티를 만들 때, applicantId와 respondentId 모두 회원이기 때문에 위의 코드와 같이 ```@ManyToOne```으로 연관관계 매핑을 맺었다. 하지만 Friend와 관련된 기능 특성 상 굳이 친구관계를 확인할 때 Member 엔티티의 모든 필드를 가져올 필요가 없다고 생각했다. 단순히 Long타입의 두개의 Pk만 확인하면 되고, 확인이 완료되면 그 때 관련된 Member의 정보를 가져오면 된다고 생각하게 되었다.

***

그래서 실무에서 ManyToOne 등의 연관관계 매핑을 지양하는 이유에 대해서 찾아보게 되었다.
* ```성능 이슈```
  * ManyToOne 등의 연관관계를 매핑하면 조인을 사용하기 때문에 성능 이슈가 발생할 수 있다 
  * 특히 OneToMany에서는 LAZY 로딩으로 인한 N+1 쿼리 문제가 발생할 가능성이 높다.
* ```데이터 무결성 이슈```
  * ManyToOne 등의 연관관계를 매핑하면 외래 키(FK)를 직접 관리해야 한다. 
  * 따라서 FK 값을 관리하는 코드에서 데이터 무결성을 보장하지 않으면 데이터베이스에서 문제가 발생할 수 있다.
* ```유지보수 이슈```
  * ManyToOne 등의 연관관계를 매핑하면 두 엔티티의 관계가 복잡해질 수 있다. 이는 유지보수를 어렵게 만들 수 있다.

***

따라서 필요에 따라서 OneToMany 등의 연관관계를 매핑하기보다는 필요한 경우에는 조인을 사용하여 필요한 정보를 가져오는 방식으로 구현하는 것이 좋다고 판단하였다.  
(하지만 JPA는 직접 쿼리를 짜지 않고 더욱 간편히 사용할 수 있다는 장점이 있기 때문에 필요한 곳에서만 연관관계를 맺자!)  

#### 수정된 Friend 엔티티

```java
public class Friend {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String applicantId; // 신청인 Id
 
    private String respondentId; // 피신청인 Id
    
    ...
}
```

```java
@Repository
public interface FriendRepository extends JpaRepository<Friend, Long> {
    @Query("select distinct m from Member m inner join Friend f on (f.applicant.id =:id or f.respondent.id =:id) where f.status = 'ACTIVE'")
    List<Member> findAllFriendsByMemberId(Long id);
}
```

따라서 연관관계 매핑을 사용했을 때와 그렇지 않을 때의 실행시간을 테스트해보았다.

<img width="301" alt="스크린샷 2023-04-21 오후 4 49 17" src="https://user-images.githubusercontent.com/97823928/233576063-ffbdefde-bc28-4caa-a3c6-15f06d03b19b.png">

사실 의문인게, 데이터베이스 내에 동일한 양의 데이터가 존재하는데 실행시간 차이가 꽤 많이 난다는 것이다.  
연관관계 매핑을 사용하지 않을 때의 실행시간에 0ms이길래 의문이 생겨 포스트트맨으로도 테스트를 해보았다...

#### 연관관계 매핑을 사용하지 않았을 때

<img width="800" alt="스크린샷 2023-04-21 오후 5 04 55" src="https://user-images.githubusercontent.com/97823928/233579432-e829ffbd-aba7-4554-9edb-cfd8390b6fb1.png">

#### 연관관계 매핑을 사용했을 때

<img width="800" alt="스크린샷 2023-04-21 오후 5 07 55" src="https://user-images.githubusercontent.com/97823928/233580069-9fb886e6-1565-4525-93c2-1e5e9d4fc49a.png">

**포스트맨이 정확한 지표가 되지 않겠지만, API를 여러번 실행해본 결과 연관관계 매핑을 사용하지 않았을 때 상대적으로 더 적은 실행시간을 가졌다.**

## 결론 ?

결론을 한마디로 정리해보자면 **연관관계 매핑에 대한 고민은 끝이 없다**는 것이다.  

연관관계 매핑을 사용하게 되면 직접 쿼리를 짜지 않아도 되는 장점이 있다. Friend 엔티티의 관계를 이용하여 친구 목록을 가져오기 때문에, Friend 엔티티와 연관된 다른 엔티티를 가져와야 하는 경우 편리하다. 하지만, Friend 엔티티를 조회할 때 많은 양의 데이터를 가져와야 하기 때문에, 성능상의 단점이 있다는 것이다. 특히, 친구 요청이나 친구 삭제 등과 같이 Friend 엔티티의 상태를 변경하는 작업이 자주 일어나는 경우, 영속성 컨텍스트와 데이터베이스 간에 불필요한 데이터 로딩이 발생하여 성능 저하가 발생할 수도 있을 것 같다.

반면에, 연관관계 매핑을 사용하지 않은 코드는 Member 엔티티만을 직접 조회하기 때문에 성능면에서 유리할 것이다. 그러나, Friend 엔티티와의 관계를 이용할 수 없기 때문에 Friend 엔티티와 연관된 다른 엔티티를 가져와야 하는 경우에는 추가적인 쿼리가 필요하다는 번거로움이 존재한다.

이러한 장단점이 존재하지만 어떤 것이 옳은 선택인지는 잘 모르겠다. 하지만 Friend 엔티티에서는 연관관계 매핑을 사용하지 않지만, 연관관계 매핑을 사용하는 것이 좋은지/나쁜지에 대해 직접 테스트해본 것만으로 좋은 경험이 되었던 프로젝트였다.
