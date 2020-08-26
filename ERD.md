# 우리의 DB는 이렇게 설계되었습니다.

![image](https://user-images.githubusercontent.com/39961261/89990850-ebba3480-dcbd-11ea-8485-cdf62c86384a.png)


## 부가 설명

- User의 password는 해시값으로 관리됩니다.
- Document의 dataURL은 md 파일을 가지고 있는 object storage의 주소 입니다.
- HotChart는 인기글을 나타냅니다. 갯수는 100개로 제한됩니다.
	- HotChart는 일정 시간마다 반복적으로 업데이트되며 Table drop 해당 테이블의 최소 조회수보다 많은 조회수를 가진 게시물들이 모두 삽입 됩니다.
	- 이후 해당 테이블만을 조회수를 기준으로 소팅한 후 100개까지만 잘라내는 연산을 수행합니다.
	- 전체 데이터에 대한 소팅을 안함으로써 소팅의 연산 작업량을 획기적으로 줄일 수 있습니다,
- Tag의 name에는 인덱스가 붙습니다. 이를 통해 해시태그 기반의 빠른 검색을 수행할 수 있습니다.

### 참조

https://dbdiagram.io/d/5f2297bf7543d301bf5d4925

```
Table User{
  id long [pk, increment] // auto-increment
  user_id varchar
  password varchar
  nickname varchar
  rank Enum
  location location
}

Table Document{
  id long [pk]
  title varchar
  like int
  dislike int
  last_version_id long [ref: > DocumentVersion.id]
  view_count int
  category varchar
}

Table Comment{
  id long [pk]
  document_id long [ref: > Document.id]
  user_id long [ref: > User.id]
  contents text
  created_at timestamp
  is_modified boolean
}

Table DocumentVersion {
  id long [pk]
  document_id long [ref: > Document.id]
  dataURL varchar
  thumnailURL varchar
  contributer_id long [ref: > User.id]
  flag int
  created_at timestamp
  diff text
}

Table DocumentHashTag {
  id long[pk]
  document_id long [ref: > Document.id]
  hashtag_id long [ref: > HashTag.id]
}

Table HashTag{
  id long[pk]
  name varchar // index
}

Table HotChart{
  document_id long [ref: > Document.id]
}

```