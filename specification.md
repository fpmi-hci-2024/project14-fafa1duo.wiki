<!-- ![Music Diagram](https://www.plantuml.com/plantuml/png/LOz12eCm44NtESN7lOlglWXkMoYK7c28emPY0fDnKKhltfWMjBiFyzw3wPAIwBfuutbKQ8IuQLOCJjYgYy6GrIYehcjo5XUNb0DB1Kh8qWPHc3oZt6-UT8oou6M0DR6bnAY-qjOkK74V_Uc8zCAaZEm_VQP_I7D4xZC9_nLQypQBHrsVjzm-ctssfkCmvFS-) -->
# Спецификация проекта блоа о Музыке Беларуси и Китая

## Функциональные требования
Функциональные требования представлены в виде 'Use Case' диаграммы и сценария одного из вариантов испльзования.

<details> 
  <summary>Код диаграммы на языке PlantUML--Use Case Diagram</summary>

```plantuml
@startuml
left to right direction
actor "Music Blogger" as blogger
actor "Visitor" as visitor
actor "Admin" as admin

rectangle "Music Blog System" {
  usecase "Login" as UC1
  usecase "Register" as UC2
  usecase "Create Music Article" as UC3
  usecase "Upload Audio Sample" as UC4
  usecase "Manage Articles" as UC5
  usecase "Read Articles" as UC6
  usecase "Listen to Audio Samples" as UC7
  usecase "Comment on Articles" as UC8
  usecase "Search Articles" as UC9
  usecase "Review Articles" as UC10
}

blogger --> UC1
blogger --> UC2
blogger --> UC3
blogger --> UC4
blogger --> UC5

visitor --> UC6
visitor --> UC7
visitor --> UC8
visitor --> UC9

admin --> UC1
admin --> UC10

UC3 .> UC4 : includes
UC6 .> UC7 : includes
@enduml
```
</details>

![](specification/specification.png)

<details> 
  <summary>Код диаграммы на языке PlantUML--Detailed Use Case Scenario</summary>

```plantuml
@startuml
left to right direction
actor "Music Blogger" as blogger
rectangle "Create Music Article" {
  usecase "Write Article Content" as UC1
  usecase "Select Country (Belarus/China)" as UC2
  usecase "Upload Audio Sample" as UC3
  usecase "Add Tags" as UC4
  usecase "Preview Article" as UC5
}
blogger --> UC1
blogger --> UC2
blogger --> UC3
blogger --> UC4
blogger --> UC5
@enduml
```
</details>

![](specification/specification-1.png)



## Диаграммы деятельности

<details> 
<summary>Код диаграммы на языке PlantUML--Creating a music article</summary>

```plantuml
@startuml
start
:Music Blogger Login;
if (Authentication Successful?) then (yes)
  :Create Music Article;
  :Select Country (Belarus/China);
  :Upload Music Sample;
  :Publish Article;
else (no)
  :Display Error;
endif
stop
@enduml
```
</details>

![](specification/specification-2.png)

<details> 
<summary>Код диаграммы на языке PlantUML--The article review process</summary>

```plantuml
@startuml
start
:Admin reviews new article;
if (Article meets guidelines?) then (yes)
  :Approve article;
  :Publish article;
else (no)
  :Return article to author;
  :Notify author of required changes;
endif
stop
@enduml
```
</details>

![](specification/specification-3.png)

<details> 
<summary>Код диаграммы на языке PlantUML--User registration process</summary>

```plantuml
@startuml
start
:User enters registration details;
:System validates input;
if (Input valid?) then (yes)
  :Create user account;
  :Send verification email;
  :User verifies email;
  :Activate account;
else (no)
  :Display error message;
  :Ask user to correct input;
endif
stop
@enduml
```
</details>

![](specification/specification-4.png)


## Диаграмма классов

<details> 
<summary>Код диаграммы на языке PlantUML--User registration process</summary>

```plantuml
@startuml
class User {
  -id: int
  -username: string
  -email: string
  -country: string
  -password_hash: string
  +createArticle()
  +commentOnArticle()
}

class Article {
  -id: int
  -title: string
  -content: text
  -country: string
  -authorId: int
  -audioSampleId: int
  -createdAt: datetime
  -updatedAt: datetime
  +publish()
  +edit()
}

class AudioSample {
  -id: int
  -filename: string
  -duration: int
  -articleId: int
  +play()
  +pause()
}

class Comment {
  -id: int
  -content: text
  -userId: int
  -articleId: int
  -createdAt: datetime
  +edit()
  +delete()
}

class Tag {
  -id: int
  -name: string
}

User "1" -- "*" Article : writes
Article "1" -- "1" AudioSample : has
Article "*" -- "*" Tag : categorized by
User "1" -- "*" Comment : writes
Article "1" -- "*" Comment : has
@enduml
```
</details>

![](specification/specification-5.png)


## Диаграммы последовательности

<details> 
<summary>Код диаграммы на языке PlantUML--Creating an article</summary>

```plantuml
@startuml
actor "Music Blogger" as Blogger
participant "Blog System" as System
database "Database" as DB

Blogger -> System: Create Music Article
System -> DB: Save Article and Music Data
DB --> System: Save Successful
System --> Blogger: Display Article
@enduml
```
</details>

![](specification/specification-6.png)

<details> 
<summary>Код диаграммы на языке PlantUML--User registration</summary>

```plantuml
@startuml
actor User
participant "Registration Form" as Form
participant "User Service" as UserService
database "User Database" as DB

User -> Form : Fill registration details
Form -> UserService : Submit registration data
UserService -> DB : Check if username exists
DB --> UserService : Username availability
alt Username available
    UserService -> DB : Create new user
    DB --> UserService : User created
    UserService --> Form : Registration successful
    Form --> User : Display success message
else Username taken
    UserService --> Form : Username already exists
    Form --> User : Display error message
end
@enduml
```
</details>

![](specification/specification-7.png)

<details> 
<summary>Код диаграммы на языке PlantUML--Publishing an article</summary>

```plantuml
@startuml
actor "Music Blogger" as Blogger
participant "Article Form" as Form
participant "Article Service" as ArticleService
participant "Audio Service" as AudioService
database "Article Database" as ArticleDB
database "Audio Database" as AudioDB

Blogger -> Form : Create new article
Blogger -> Form : Upload audio sample
Form -> AudioService : Submit audio file
AudioService -> AudioDB : Store audio file
AudioDB --> AudioService : Audio ID
AudioService --> Form : Audio upload successful
Blogger -> Form : Submit article
Form -> ArticleService : Submit article data
ArticleService -> ArticleDB : Store article
ArticleDB --> ArticleService : Article stored
ArticleService --> Form : Article published
Form --> Blogger : Display success message
@enduml
```
</details>

![](specification/specification-8.png)


## Диаграмма компонентов

<details> 
<summary>Код диаграммы на языке PlantUML--Component Diagram</summary>

```plantuml
@startuml
package "Frontend" {
  [User Interface]
  [Music Player]
}

package "Backend" {
  [Article Service]
  [Audio Management]
  [User Service]
}

database "Database" {
  [Article Data]
  [Audio Data]
  [User Data]
}

[User Interface] --> [Article Service]
[User Interface] --> [User Service]
[Music Player] --> [Audio Management]
[Article Service] --> [Article Data]
[Audio Management] --> [Audio Data]
[User Service] --> [User Data]
@enduml
```
</details>

![](specification/specification-9.png)


## Диаграмма пакетов

<details> 
<summary>Код диаграммы на языке PlantUML--Packet Diagram</summary>

```plantuml
@startuml
package "Frontend" {
    [User Interface]
    [Audio Player]
}

package "Backend" {
    package "Services" {
        [User Service]
        [Article Service]
        [Audio Service]
    }
    
    package "Data Access" {
        [User Repository]
        [Article Repository]
        [Audio Repository]
    }
}

package "Database" {
    database "User DB"
    database "Article DB"
    database "Audio DB"
}

[User Interface] --> [User Service]
[User Interface] --> [Article Service]
[Audio Player] --> [Audio Service]

[User Service] --> [User Repository]
[Article Service] --> [Article Repository]
[Audio Service] --> [Audio Repository]

[User Repository] --> [User DB]
[Article Repository] --> [Article DB]
[Audio Repository] --> [Audio DB]
@enduml
```
</details>

![](specification/specification-10.png)


## Диаграмма развертывания

<details> 
<summary>Код диаграммы на языке PlantUML--Deployment Diagram</summary>

```plantuml
@startuml
node "User Device" {
  [Web Browser]
}

cloud "Server" {
  [Web Application]
  [Audio Storage]
}

database "Database" {
  [MongoDB]
}

[Web Browser] --> [Web Application] : HTTPS
[Web Application] --> [Audio Storage] : File Access
[Web Application] --> [MongoDB] : Data Access
@enduml
```
</details>

![](specification/specification-11.png)


## Схема базы данных (ERD)

<details> 
<summary>Код диаграммы на языке PlantUML--Deployment Diagram</summary>

```plantuml
@startuml
!define table(x) class x << (T,#FFAAAA) >>
!define primary_key(x) <u>x</u>
hide methods
hide stereotypes

table(users) {
  primary_key(id) : int
  username : varchar
  email : varchar
  country : varchar
  password_hash : varchar
}

table(articles) {
  primary_key(id) : int
  title : varchar
  content : text
  country : varchar
  author_id : int
  audio_sample_id : int
  created_at : timestamp
  updated_at : timestamp
}

table(audio_samples) {
  primary_key(id) : int
  filename : varchar
  duration : int
  article_id : int
}

table(comments) {
  primary_key(id) : int
  content : text
  user_id : int
  article_id : int
  created_at : timestamp
}

table(tags) {
  primary_key(id) : int
  name : varchar
}

table(article_tags) {
  primary_key(article_id) : int
  primary_key(tag_id) : int
}

users ||--o{ articles : writes
users ||--o{ comments : writes
articles ||--o{ comments : has
articles ||--|| audio_samples : has
articles }o--o{ tags : categorized by
(articles, tags) .. article_tags
@enduml
```
</details>

![](specification/specification-12.png)