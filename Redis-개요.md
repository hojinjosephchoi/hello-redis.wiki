# Redis 개요
- Redis는 **REmote DIctionary System**의 약자로, 메모리 기반의 Key / Value Store이다.
- Cassandra 나 HBase와 같은 NoSQL DBMS로 분류되기도 함.
- memcached와 같은 In memory 솔루션으로 분류되기도 함.
- 성능은 memcached에 버금가면서 다양한 데이터 구조체를 지원
- Message Queue, Shared Memory, Remote Dictionary 용도로도 사용 가능

## Key/Value Store
![Key Value](http://cfile24.uf.tistory.com/image/1377533B4FFBD9D10564F8)

- 기본적으로 Key/Value Store
- 특정 키 값에 값을 저장하는 구조
- PUT / GET Operation 지원
- 모든 데이터는 메모리에 저장 > 매우 빠른 write / read 속도 보장
- 전체 저장 가능한 데이터 용량은 물리적인 메모리 크기를 넘어설 수 없다. (확인 필요..)

## 다양한 데이터 타입
- Value가 memcached처럼 단순한 Object가 아닌, 자료구조를 갖기 때문에 큰 차이가 있다.


### String
- 일반적인 문자열로 최대 512MB 길이까지 지원
- Text 문자열 뿐만 아니라 Integer와 같은 숫자, JPEG같은 Binary File까지 저장 가능
- [string명령어](https://redis.io/commands#string)


### Set
![Set](http://cfile25.uf.tistory.com/image/1572E6364FFBD9FA07EA85)

- string의 집합
- 여러개의 값을 하나의 value 내에 넣을 수 있음
- 블로그 포스트의 tag 등에 사용 가능
- set 간 연산 지원

> 집합(set)인 만큼 교집합, 합집합, 차이(Differences)를 매우 빠른 시간내 추출 가능

- [set명령어](https://redis.io/commands#set)


### Sorted Set
![Sorted Set](http://cfile2.uf.tistory.com/image/111999394FFBDA1215A2C0)

- set에 'score' 필드가 추가된 데이터 형
- Score는 일종의 '가중치' 역할을 함
- 게임의 랭킹시스템 등에 사용 가능
- 오름차순으로 내부 정렬되어있음
- score값 범위에 따른 쿼리(range query), top rank에 따른 쿼리 등이 가능
- [sorted set 명령어](http://redis.io/commands#sorted_set)


### Hashes
![Hashes](http://cfile25.uf.tistory.com/image/140B503C4FFBDA282572EA)

- Hash는 value 내 field/string value 쌍으로 이루어진 테이블을 저장하는 데이터 구조체
- RDBMS에서 PK 1개와 string 필드 하나로 이루어진 테이블이라고 이해하면 됨
- [hashes 명령어](https://redis.io/commands#hash)


### List
![List](http://cfile25.uf.tistory.com/image/206F833B4FFBDA4419B30F)

- string들의 집합으로 저장되는 데이터 형태인 set과 유사함
- 일종의 양방향 Linked List와 유사함
- List 앞과 뒤에서 Push / Pop 연산을 이용해서 데이터 삽입/삭제 가능
- 지정된 Index값을 이용해서 지정된 위치에 데이터 넣거나 뺄 수 있음
- [list 명령어](https://redis.io/commands#list)


### 데이터 구조체 요약
- value가 일반적인 string 뿐만 아니라 set, list, hash와 같은 집합형 데이터 구조를 지원
- 저장된 데이터에 대한 연산이나 추가 작업 가능 (합집합, 교집합, Range Query 등)
- set은 일종의 집합, sorted set은 오름차순 정렬 집합, hash는 키 기반의 테이블, list는 linked list와 같은 특성을 지님
- 집합형 데이터 구조 (set, list, hash)는 redis에서 하나의 key 당 총 2^32개의 데이터를 저장 가능 

> 이론적으로는 2^32개이나 최적의 성능을 낼 수 있는 것은 일반적으로 1,000개 ~ 5,000개 사이로 알려짐

![전체 데이터구조](http://cfile1.uf.tistory.com/image/202A37504FFBDA60262DD2)

---

## Persistence
- Redis는 데이터를 Disk에 저장할 수 있다.
- memcached의 경우 메모리에만 데이터를 저장하기 때문에 서버 shutdown 된 후 데이터 유실
- redis는 shutdown 후 restart하더라도 Disk에 저장해놓은 데이터를 다시 읽어서 메모리에 Loading 가능
- 데이터 저장방법 2가지로 **Snapshotting(RDB)** 방식, **AOF(Append on file)** 두가지가 있다.

### Snapshotting (RDB) 방식
- 순간적으로 메모리에 있는 내용을 Disk에 전체를 옮겨 담는 방식
- SAVE / BGSAVE 두가지 방식
- SAVE : blocking 방식으로, 순간적으로 redis의 모든 동작 정지시키고 그 때의 snapshot을 disk에 저장
- BGSAVE : nono-blocking 방식, 별도의 process띄운 후 명령어 수행당시의 메모리 snapshot을 disk에 저장
- 장점 : 메모리 snapshot을 그대로 뜬 것, 서버 restart 시 snapshot만 load하면 되므로 restart가 빠름
- 단점 : snapshot 추출 시간이 오래 걸리며, snapshot 추출 후 서버가 down되면 snapshot이후의 데이터는 유실됨.

### AOF (Append on File) 방식
- redis의 모든 write / update 연산 자체를 모두 log 파일에 기록하는 형태
- 서버가 재 시작될 때 기록된 write / update operation을 순차적으로 재 실행하며 데이터 복구
- operation이 발생할 때마다 매번 기록하기 때문에 RDB방식과 달리 특정 시점이 아닌, 항상 현재시점까지의 로그를 기록할 수 있다.
- 기본적으로 non-blocking call이다.
- 장점 : Log file에 대해서만 append하기 때문에 log write 속도가 빠르며, 어느 시점에 server가 down되더라도 데이터 유실 발생 안함.
- 단점 : 모든 write/update operation에 대해 log를 남기기 때문에 로그 데이터 양이 RDB방식에 비해서 과대하게 크며, 복구시 저장된 write/update operation을 다시 replay하기 때문에 restart 속도가 느림.

### 권장 사항
- RDB와 AOF 방식의 장/단점을 상쇄하기 위해 두가지 방식을 혼용함
- 주기적으로 snapshot으로 백업
- 다음 snapshot까지의 저장을 AOF방식으로 수행
- [참고](https://redis.io/topics/persistence)

---

## Pub / Sub Model
![PubSub](http://cfile27.uf.tistory.com/image/172BA9474FFBDA8604CE07)

- JMS나 IBM MQ와 같이 **메시징**에 활용가능
- 1:1 형태의 Queue 뿐만 아니라 1:N 형태의 Publish / Subscribe 메시징 지원
- 하나의 Client가 메시지를 Pub하면 해당 Channel에 연결되어있는 다수의 클라이언트가 메시지를 받을 수 있다.
- Redis는 Pattern Matching을 통해 다수의 Channel에서 메시지를 Sub할 수 있다.


---

## Replcation Topology
- NoSQL 계열의 Key/Value Store인데 반해 **횡적 확장성을 지원하지 않음**
- 즉, 클러스터링 기능이 없음 (2.4.15버전 이후 확인 필요..)
- Scalability와 성능에 제약사항이 있는데, Master / Slave 구조의 Replication(복제)를 지원하기 때문에 성능부분에 있어서 어느정도 커버 가능

### Master / Slave Replication이란
![master/slave](http://cfile24.uf.tistory.com/image/141E2E4A4FFBDA9A1924C1)

- redis의 master node에 write된 내용을 slave node에 복제하는 것
- 1개의 master node는 n개의 slave node를 가질 수 있음
- slave node도 그에 대한 slave node를 또 가질 수 있음
- master / slave간 복제는 non-blocking상태로 이루어짐
- 즉, master node에서 write나 query 연산을 하고 있을 때에도 background로 slave node에 데이터를 복사할 수 있음
- master / slave간 데이터 불일치성 유발하기도 함.

> master node에 wrtie한 데이터가 slave에 복제중일 때, slave node에서 데이터 조회 시 이전의 데이터가 조회될 수도 있음.


### Query Off Loading을 통한 성능 향상
- 동시접속자 수나 처리 속도를 늘릴 수 있다.

> 데이터 저장용량은 늘릴 수 없다

- master node는 write only, slave node는 read only로 사용하는 방법
- Oracle, MySQL과 같은 RDBMS에서도 많이 사용하는 아키텍처 패턴
- 대부분의 DB트랜잭션은 웹시스템의 경우 write가 10~20%, read가 70~90%
- Read 트랜잭션을 분산시킨다면 처리시간과 속도를 비약적으로 증가시킬 수 있음
- Redis는 value에 대한 여러가지 연산 (합집합, 교집합, Range Query) 등을 수행하기 때문에, 단순 put/get만 하는 NoSQL이나 memcached에 비해 read에 사용되는 resource양이 상대적으로 높기 때문에 redis의 성능을 높이기 위해서 효과적인 방법이다.


### Sharding을 통한 용량 확장
![Sharding](http://cfile3.uf.tistory.com/image/1866934D4FFBDAB51468BA)

- 여러개의 redis서버를 구성한 후, 데이터를 일정 구역별로 나눠서 저장
- 일반적인 RDBMS나 NoSQL에서도 많이 사용하는 아키텍처
- Redis 서버별로 저장하는 Key 대역폭을 정해놓은 후 나눠서 저장
- 데이터 분산 통제권은 Client가 가지며, Client의 애플리케이션 로직으로 처리

> 2.4.15에서는 Clustering을 지원하지 않아서 sharding을 쓸수밖에 없지만.. 현재는 아마 포함되었을 것... 확인 필요


---

## Expiration
- Redis는 데이터에 대해서 생명주기를 정해 일정 시간이 지나면 자동으로 삭제되게 함
- Redis가 Expire된 데이터를 삭제하는 정책은 내부적으로 **Active 방식과 Passive 방식** 두가지 방법을 사용
- Active : Client가 expired된 데이터에 접근하려고 했을 때, 그때 체크해서 지우는 방법
- Passive : 주기적으로 key들을 random으로 100개만 (전부가 아니라) 스캔해서 지우는 방식
- Expired Time이 지난 후 클라이언트에 의해서 접근되지 않은 데이터는 Active방식으로 인해서 지워지지 않고 Passive 방식으로 지워야 함
- Passive 방식의 경우 전체 데이터를 Scan하는 것이 아니기 때문에 Redis에는 항상 Expired 되었으나 지워지지 않은 Garbage데이터가 존재할 수 있는 원인이 된다.



# References
[redis Introduction](http://bcho.tistory.com/654)