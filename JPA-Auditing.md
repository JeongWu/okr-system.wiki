# JPA Auditing
-  Spring Data JPA에서 시간에 대해서 자동으로 값을 넣어주는 기능
- 생성일자, 수정일자, 식별자 같은 필드 및 컬럼
- 생성시간/수정시간이 필요할때

## BaseTimeEntity 생성
```
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeEntity {
@CreatedDate
    private LocalDateTime createdDate;

    @LastModifiedDate
    private LocalDateTime modifiedDate;

    public LocalDateTime getCreatedDate() {
        return createdDate;
    }

    public LocalDateTime getModifiedDate() {
        return modifiedDate;
    }
}
```
# Instant와 LocalDateTime의 다른점
