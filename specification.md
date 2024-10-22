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
