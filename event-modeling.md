# Проектирование системы метода  Event Modeling 

## Обзор системы
Используйте методы моделирования событий для описания рабочего процесса и взаимодействия системы музыкальных блогов.

## Таблица Event Model

<details> 
<summary>Код диаграммы на языке PlantUML--Event Model Overview</summary>

```plantuml
@startuml 
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

|User Interface|
|Commands|
|Events|
|Views|
|Storage|

|User Interface|
start
:User visits blog;

|Commands|
:Register User Command;
:Create Article Command;
:Upload Audio Command;

|Events|
:User Registered;
:Article Created;
:Audio Uploaded;

|Views|
:User Profile View;
:Article List View;
:Audio Player View;

|Storage|
:User Data;
:Article Content;
:Audio Files;

stop
@enduml
```
</details>

![](event-modeling/event-modeling.png)