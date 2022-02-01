## Item 13: How to Adopt a Fluent API Style in Entities

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item13/src/main/java/com/oognuyh/item13)

1. Fluent Style은 주로 가독성과 codeflowing sensation을 생성하도록 설계됨
1. Fluent Style은 Entity Setters 또는 추가적인 메서드를 통해 구현 가능
    1. Entity Setters
        ```
        public Parent addChild(Child child) {
            this.children.add(child);
            child.setParent(this);
            return this;
        }

        public Parent setName(String name) {
            this.name = name;
            return this;
        }
        ```
        위와 같은 방식으로 void 대신 this를 반환하면서 구현할 수 있지만, Lombok을 사용하면 @Accessors(chain = true)를 통해 아래와 같이 더 쉽게 구현 가능
        ```
        @Accessors(chain = true)
        public class Parent implements Serializable {
        ```
    1. Additional Methods
        ```
        public Parent id(Long id) {
            this.id = id;
            return this;
        }
        ```
        위와 같은 방식으로 Setters 대신 해당 메서드를 통해 구현할 수 있지만, 마찬가지로 Lombok을 사용하면 @Accessors(chain = true, fluet = true)를 통해 아래와 같이 더 쉽게 구현 가능
        ```
        @Accessors(chain = true, fluent = true)
        public Parent implments Serializable {
        ```


## Item 14: How to Populate a Child-Side Parent Association via a Hibernate-Specific Proxy

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item14/src/main/java/com/oognuyh/item14)

1. findById() 또는 getById()로 id를 통해 개체를 가져올 수 있음
    1. findById()은 EntityManager#find()를 통해 개체를 불러오며, 이는 개체를 Persistence Context, Second Level Cache, or Database를 통해 선언된 개체 매핑과 같은 타입으로 리턴. 그러므로, 부모 개체를 찾는 조회문이 추가적으로 실행

    1. getById()
        스프링은 EntityManager#getReference()를 통해 개체를 불러오며, 이는 Hibernate-specific object를 리턴. 그러므로, findById()와 다르게 추가적인 조회문이 실행되지 않으며, 단순히 외래키를 설정할 때 사용하면 좋음


## Item 15: : How to Use Java 8 Optional in Persistence Layer

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item15/src/main/java/com/oognuyh/item15)

1. Entities
    1. Optional은 Serializable이 아니므로 Entity Field에 사용하지 않음
    1. 생성자나 Setter 매개변수로 사용하지 않음
    1. 원시 타입이나 콜렉션을 반환하는 Getter에 사용하지 않음
    1. 기본키의 Getter에 사용하지 않음
1. Repositories
    1. findById()와 같은 메서드들을 통해 사용할 수 있음
    1. Optional을 반환형으로 JPQL이나 native query를 통해 사용할 수 있음


## Item 16: How to Write Immutable Entities

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item16/src/main/java/com/oognuyh/item16)

1. Immutable Entity는 Second Level Cache에 분해된 상태 대신 entity reference로 저장되어 개체를 재구성하는 데 따른 성능 패널티를 예방할 수 있음
1. @Immutable를 반드시 사용해야 하며, 어떠한 종류의 연관 간계를 포함하지 않고 hibernate.cache.use_reference_entries = true로 설정
1. EhCache를 활용한 구현
    ```
    @Entity
    @Immutable
    @Cache(usage = CacheConcurrencyStrategy.READ_ONLY, region = "Author"
    public class Author implements Serializable {
    ```
    > CacheConcurrencyStrategy는 변경이 없는 개체에 사용하는 READ_ONLY, 분산된 XA 트랜잭션에서 캐시 변경이 되는 TRANSACTIONAL, soft lock을 사용해 일관성을 보장하는 READ_WRITE, 그리고 캐시와 데이터베이스 간의 일관성을 보장하지 않아 동시에 수정될 가능성이 거의 없을 때 사용하는 NONSTRICT_READ_WRITE가 있음

    > hibernate.generate_statistics = true로 설정하여 Statistics을 활용한 확인 가능
    1. Create  
        Second Level Cache Put Count 증가
    1. Read  
        Second Level Cache Hit Count 증가
    1. Update  
        수정할 수 없는 개체이기 때문에 오류없이 무시
    1. Delete  
        Second Level Cache에서 개체를 가지고 와서 Second Level Cache Hit Count 증가하고 Database와 Second Level Cache에서 삭제


## Item 17: How to Clone Entities

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item17/src/main/java/com/oognuyh/item17)

1. 개체를 복사하는 방법에는 직접, 생성자, 라이브러리, clone(), JSON, 그리고 직렬화 등 다양한 방법이 있음
1. 연관 개체를 복사하는 방법을 제어하려면 생성자를 통해 구현하는 것이 완전하게 제어할 수 있음
    1. 양방향 @ManyToMany 관계에서 개체를 복사하고 하위 개체는 연관 관계만 설정
        ```
        public Author(Author author) {
            this.genre = author.getGenre();
            books.addAll(author.getBooks());
        }
        ```
        Author 삽입문, Book 수만큼 Join table에 삽입문이 실행
    1. 개체와 더불어 하위 개체도 복사
        ```
        public Author(Author author) {
            this.genre = author.getGenre();
            author.getBooks.forEach(book -> addBook(new Book(book)));
        }
        ```
        Author 삽입문, Book 수만큼 삽입문, 그리고 Join table에 대한 삽입문이 실행


## Item 18: Why and How to Activate Dirty Tracking

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item18/src/main/java/com/oognuyh/item18)

1. Dirty Checking은 영속성 컨텍스트 내의 개체 상태가 변화했을 때, save()를 실행하지 않아도 두 개의 스냅샷을 생성해서 비교하여 변경을 반영
1. Hibernate는 개체이 한 속성만 변경되어도 모든 관리되는 개체를 스캔한다는 점에 유의
1. Hibernate 5부터 Dirty Checking 메커니즘은 자체 속성의 변경 사항을 추적하는 Dirty Tracking 메커니즘에 의존
1. Dirty Tracking 메커니즘은 개체 수가 많을 수록 더 나은 성능을 제공


## Item 19: How to Map a Boolean to a Yes/No

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item19/src/main/java/com/oognuyh/item19)



## Item 20: The Best Way to Publish Domain Events from Aggregate Roots

### :eyes: [View code](https://github.com/oognuyh/java-persistence-study/tree/master/chapter2/item20/src/main/java/com/oognuyh/item20)