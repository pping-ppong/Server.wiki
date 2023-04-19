# QueryDsl을 이용한 조회 성능 개선기

## Why : 왜 개선이 필요한가?

### 💬 앱 특성 상 조회, 수정이 빈번하다!

핑퐁은 나의 할 일을 관리하는 애플리케이션이기도 하나, 팀플의 할 일들을 관리하는 목적으로 개발된 애플리케이션이다.  
사용자들은 팀플을 위한 할 일들을 생성, 수정, 삭제하고 이러한 일들을 상대방에게 지속적으로 넘길수(toss) 있다.  
즉, 애플리케이션 특성상 조회 기능을 굉장히 많이 사용하며, 상태 변경도 상당히 많이 발생한다.   
그래서 관련 API를 호출했을 때의 성능이 주요 관심사였으며, 이를 더욱 개선해보고자 하였다.    
친구 신청 API를 호출했을 때 조회 성능을 확인해보고자 하였다.  

### Example
```유저A(pk = 1)```와 ```유저B(pk =2)```가 존재하고 유저A가 B에게 친구신청을 한다고 가정했을 때,
* 유저A가 B에게 친구 신청을 했는지 (데이터 베이스 내 필드 status가 WAIT(대기중)인지)
* 유저B가 A에게 이미 친구 신청을 보낸 것이 있는지 (status가 WAIT인 것이 있는지)
* 유저A, B가 이미 친구 상태인지 (status가 ACTIVE인지)

이러한 내용들을 확인하기 위해서는 다음과 repository내에 @Query를 사용해서 직접적으로 쿼리를 작성하였다.

### 💬 Repository 내의 메서드가 매우 복잡하다
```java
@Repository
public interface FriendRepository extends JpaRepository<Friend, Long> {

    // 1. 친구 상태가 대기인지 확인
    @Query("select count(f.id) > 0 from Friend f where f.applicant.id =:applicantId and f.respondent.id =:respondentId and f.status = 'WAIT'")
    boolean existsWaitRequestByApplicantIdAndRespondentId(@Param("applicantId") Long applicantId, @Param("respondentId") Long respondentId);

    // 2. 친구 상태가 active인지 확인
    @Query("select count(f.id) > 0 from Friend f where f.applicant.id =:applicantId and f.respondent.id =:respondentId and f.status = 'ACTIVE'")
    boolean existsActiveRequestByApplicantIdAndRespondentId(@Param("applicantId") Long applicantId, @Param("respondentId") Long respondentId);

    // 3. 친구 상태가 wait인 것을 가져온
    @Query("select f from Friend f where f.applicant.id =:applicantId and f.respondent.id =:respondentId and f.status = 'WAIT'")
    Optional<Friend> findWaitRequestByApplicantIdAndRespondentId(Long applicantId, Long respondentId);

    // 4. 나의 친구수 조회하기
    @Query("select count(f.id) from Friend f where (f.applicant.id =:id or f.respondent.id =:id) and f.status = 'ACTIVE'")
    int findFriendCount(Long id);

    // 5. memberId로 친구 리스트 조회하기
    @Query("select f from Friend f where (f.applicant.id =:id or f.respondent.id =:id) and f.status = 'ACTIVE'")
    List<Friend> findAllFriendsByMemberId(Long id);

    // 6. 친구 상태인지 확인하기
    @Query("select count(f.id) > 0 from Friend f where (f.applicant.id =:loginUserId or f.respondent.id =:loginUserId) " +
            "and (f.applicant.id =:searchedUserId or f.respondent.id =:searchedUserId) and f.status = 'ACTIVE'")
    boolean isFriend(Long loginUserId, Long searchedUserId);
}
```
_위의 내용은 친구 신청에서만 사용하는 쿼리들은 아니며, 친구 수락 및 거절, 친구 조회등에 사용하는 쿼리들을 포함한다._  
하지만 내가 처음에 짠 코드만 봐도 굉장히 긴 메서드명과 정확히 이해할 수 없는 쿼리들로 인해 코드가 복잡하다는 첫번째 문제점을 가졌다.

### 💬 조회 성능이 좋지 않다!

사실 @Query를 통해서 직접적으로 쿼리를 작성하기 때문에 JPA 레포지토리 메서드 규칙을 지키지 않아도 된다.   
예를들어 findStatusByApplicantIdAndRespondentId(Long id, Long id, Status status)라는 메서드는 ApplicantId와 RespondentId를 통해서 Friend에 상태값이 Wait인 것을 찾겠다라는 내용을 담는데, 이러한 규칙을 지키기 않고 그저 findWaitStatus()라고 해도 무방했다. 그래서 앞서 말한 긴 메서드명은 사실상 큰 문제가 되지 않았다.

하지만 문제가 되었던 점은 ```count()```메서드이다. FriendRepository 내 메서드의 상당수가 count()메서드를 담고 있다. 
사실 해당 조건의 데이터가 존재하는지 확인 하기 위해 exists 쿼리가 필요를 사용하면 되는데, 연관관계가 복잡해지는 순간 exists쿼리는 사용할 수 없어진다. 그렇기 때문에 @Query를 통해 복잡한 쿼리를 작성하였던 것이다.

## How : 어떻게 개선했는가?

일단 count() 메서드의 문제점을 파악해보자.

#### 1. 친구 상태가 ACTIVE인지 확인하는 쿼리들 사진
<img width="806" alt="스크린샷 2023-04-20 오전 1 22 58" src="https://user-images.githubusercontent.com/97823928/233138763-14b084fa-071f-4098-b6f7-9077221c2dc4.png">

친구 상태가 ACTIVE인지 확인하는 메서드의 쿼리를 살펴보았다. 첫번째는 count() > 0 를 통해서 해당 조건을 만족하는 것이 하나라도 있으면 true를 리턴한다. 두번째는 exists()를 통해서 존재하는 한개만 조회한다. 

#### 2. 데이터가 적을 때 성능 사진

<img width="509" alt="스크린샷 2023-04-20 오전 1 25 41" src="https://user-images.githubusercontent.com/97823928/233139353-15476c20-226a-43d4-bab5-06e611bdce87.png">

결과를 살펴보면 사실상 애플리케이션의 속도에 영향을 미칠정도로 심각하다라고는 볼 수 없는 것 같다. (count()는 0.017, exists() 0.0076)   
이때 테스트 데이터는 5개밖에 존재하지 않았는데, 그래서 임의의 데이터를 300개 정도 더넣고 조회해보았다.  

#### 3. 데이터가 많을 때 성능 사진

<img width="516" alt="스크린샷 2023-04-20 오전 1 31 09" src="https://user-images.githubusercontent.com/97823928/233140659-c88e8e3d-00ee-4c6c-9b34-6d39c8ab7a85.png">

데이터를 더 많이 넣고 테스트 해보아도 exists() 성능이 더욱 좋은것을 확인할 수 있었다. 

#### 🔥 하지만 문제는 복잡한 쿼리는 exists()를 사용할 수 없다는 것이다. 🔥

## Why : QueryDsl를 사용하는가?


## 4. 결과