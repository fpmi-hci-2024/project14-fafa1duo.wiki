<!-- ![Music Diagram](https://www.plantuml.com/plantuml/png/LOz12eCm44NtESN7lOlglWXkMoYK7c28emPY0fDnKKhltfWMjBiFyzw3wPAIwBfuutbKQ8IuQLOCJjYgYy6GrIYehcjo5XUNb0DB1Kh8qWPHc3oZt6-UT8oou6M0DR6bnAY-qjOkK74V_Uc8zCAaZEm_VQP_I7D4xZC9_nLQypQBHrsVjzm-ctssfkCmvFS-) -->
# Спецификация проекта блоа о Музыке Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде 'Use Case' диаграммы и сценария одного из вариантов испльзования.

<details> 
  <summary>Код диаграммы на языке PlantUML<summary>

```plantuml
@startuml
left to right direction
actor "biogger" as bl
actor "viewer" as vw 

rectangle Blog{
usecase "View Article" as UC1
usecase "Posting Article" as UC2
usecase "Create Article" as UC3
usecase "Edit Article" as UC4
usecase "Delete Article" as UC5
usecase "Publish Article" as UC6
}

 bl --> UC1
 bl --> UC2

 vw --> UC2

 UC2 <|-- UC3
 UC2 <|-- UC4
 UC2 <|-- UC5
 UC2 <|-- UC6
@enduml
```
</details>

![](specification/specification.png)

### Сценарий "Добавить статью"