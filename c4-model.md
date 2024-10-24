# Описание архитектуры системы с использованием подхода C4 Model

## Уровень 1: Контекстная диаграмма системы (System Context Diagram)

<details> 
<summary>Код диаграммы на языке PlantUML--System Context</summary>

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

LAYOUT_WITH_LEGEND()

title System Context diagram for Music Blog System

Person(visitor, "Visitor", "A user who visits the blog")
Person(blogger, "Music Blogger", "A user who creates content")
Person(admin, "Administrator", "A user who manages the system")

System(musicBlog, "Music Blog System", "Allows users to share and discover music from Belarus and China")

System_Ext(emailSystem, "Email System", "Sends notifications")
System_Ext(storageSystem, "Storage System", "Stores audio files")

Rel(visitor, musicBlog, "Views articles and listens to music")
Rel(blogger, musicBlog, "Creates and manages content")
Rel(admin, musicBlog, "Administers system")
Rel(musicBlog, emailSystem, "Sends emails")
Rel(musicBlog, storageSystem, "Stores files")

@enduml
```
</details>

![](c4-model/c4-model.png)



## Уровень 2: Диаграмма контейнеров (Container Diagram)

<details> 
<summary>Код диаграммы на языке PlantUML--System Context</summary>

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title Container diagram for Music Blog System

Person(visitor, "Visitor", "A user who visits the blog")
Person(blogger, "Music Blogger", "A user who creates content")

System_Boundary(c1, "Music Blog System") {
    Container(web_app, "Web Application", "React", "Delivers the static content and SPA")
    Container(api, "API Application", "Node.js", "Handles all business logic")
    Container(db, "Database", "MongoDB", "Stores user data, articles")
    Container(cache, "Cache", "Redis", "Stores sessions, cache")
    Container(storage, "File Storage", "AWS S3", "Stores audio files")
}

System_Ext(email_system, "E-mail System", "Sends emails")

Rel(visitor, web_app, "Uses", "HTTPS")
Rel(blogger, web_app, "Uses", "HTTPS")
Rel(web_app, api, "Uses", "JSON/HTTPS")
Rel(api, db, "Reads from and writes to", "MongoDB Protocol")
Rel(api, cache, "Reads from and writes to", "Redis Protocol")
Rel(api, storage, "Reads from and writes to", "AWS SDK")
Rel(api, email_system, "Sends emails using", "SMTP")

@enduml

```
</details>

![](c4-model/c4-model-1.png)



## Уровень 3: Диаграмма компонентов (Component Diagram)

<details> 
<summary>Код диаграммы на языке PlantUML--System Context</summary>

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

LAYOUT_WITH_LEGEND()

title Component diagram for Music Blog API Application

Container_Boundary(api, "API Application") {
    Component(auth_controller, "Auth Controller", "Express Controller", "Handles user authentication")
    Component(article_controller, "Article Controller", "Express Controller", "Handles article operations")
    Component(media_controller, "Media Controller", "Express Controller", "Handles media uploads")
    
    Component(auth_service, "Auth Service", "Service", "Implements authentication logic")
    Component(article_service, "Article Service", "Service", "Implements article business logic")
    Component(media_service, "Media Service", "Service", "Implements media handling logic")
    
    Component(user_repo, "User Repository", "Repository", "Handles user data access")
    Component(article_repo, "Article Repository", "Repository", "Handles article data access")
    Component(media_repo, "Media Repository", "Repository", "Handles media data access")
}

Rel(auth_controller, auth_service, "Uses")
Rel(article_controller, article_service, "Uses")
Rel(media_controller, media_service, "Uses")

Rel(auth_service, user_repo, "Uses")
Rel(article_service, article_repo, "Uses")
Rel(media_service, media_repo, "Uses")

@enduml

```
</details>

![](c4-model/c4-model-2.png)



## Уровень 4: Диаграмма кода (Code Diagram)

<details> 
<summary>Код диаграммы на языке PlantUML--Code Diagram</summary>

```plantuml
@startuml
skinparam class {
    BackgroundColor White
    ArrowColor Black
    BorderColor Black
}

title Code diagram for Article Service

class ArticleController {
    +createArticle()
    +updateArticle()
    +deleteArticle()
    +getArticle()
    +listArticles()
}

class ArticleService {
    -articleRepository
    +create()
    +update()
    +delete()
    +findById()
    +findAll()
}

class ArticleRepository {
    +save()
    +update()
    +delete()
    +findById()
    +findAll()
}

class Article {
    -id: string
    -title: string
    -content: string
    -authorId: string
    -createdAt: Date
    -updatedAt: Date
}

ArticleController --> ArticleService
ArticleService --> ArticleRepository
ArticleRepository --> Article

@enduml

```
</details>

![](c4-model/c4-model-3.png)