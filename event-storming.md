# Метод EventStorming (EventStorming Method)
 В этом документе мы применяем метод EventStorming к нашему проекту блога "Музыка Китая и Беларуси".

## Крупномасштабное исследование (Big Picture)

<details> 
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml BigPicture

!define DomainEvent(name, label) rectangle "<color:black>label" as name #ffcc00 
!define Command(name, label) rectangle "<color:black>label" as name #66ccff
!define Policy(name, label) rectangle "<color:black>label" as name #cc99ff
!define Aggregate(name, label) rectangle "<color:black>label" as name #ffff99
!define ExternalSystem(name, label) rectangle "<color:black>label" as name #ffb3cc
!define ReadModel(name, label) rectangle "<color:black>label" as name #99ff99

left to right direction
title Event Storming - Big Picture: Music Blog System

package "User Management" {
    DomainEvent(userRegistered, "User Registered")
    Command(registerUser, "Register User")
    Policy(userPolicy, "Registration Rules")
    Aggregate(userAggregate, "User")
}

package "Content Management" {
    DomainEvent(articleCreated, "Article Created")
    DomainEvent(articlePublished, "Article Published")
    Command(createArticle, "Create Article")
    Command(publishArticle, "Publish Article")
    Policy(contentPolicy, "Content Rules")
    Aggregate(articleAggregate, "Article")
}

package "Media Management" {
    DomainEvent(audioUploaded, "Audio Uploaded")
    Command(uploadAudio, "Upload Audio")
    Policy(mediaPolicy, "Media Rules")
    ExternalSystem(storage, "Storage System")
    Aggregate(mediaAggregate, "Media")
}

registerUser --> userRegistered
userRegistered --> userAggregate

createArticle --> articleCreated
articleCreated --> articleAggregate
publishArticle --> articlePublished

uploadAudio --> audioUploaded
audioUploaded --> mediaAggregate
audioUploaded --> storage

@enduml
```
</details>

![](EventStorming/BigPicture.png)


## моделирование бизнес-процессов(Process Modeling)

<details> 
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml ProcessModeling

!define DomainEvent(name, label) rectangle "<color:black>label" as name #ffcc00 
!define Command(name, label) rectangle "<color:black>label" as name #66ccff
!define Policy(name, label) rectangle "<color:black>label" as name #cc99ff
!define ExternalSystem(name, label) rectangle "<color:black>label" as name #ffb3cc

left to right direction
title Event Storming - Process Modeling: Music Blog System

package "Article Creation Flow" {
    Command(initArticle, "Initialize Article")
    DomainEvent(draftCreated, "Draft Created")
    Command(addContent, "Add Music Content")
    DomainEvent(contentAdded, "Content Added")
    Command(addRegional, "Add Regional Info")
    DomainEvent(regionalAdded, "Regional Info Added")
}

package "Review Flow" {
    Command(submitReview, "Submit Review")
    DomainEvent(submitted, "Submitted")
    Command(review, "Review")
    Policy(reviewRules, "Review Rules")
    DomainEvent(reviewed, "Reviewed")
    Command(requestChanges, "Request Changes")
    DomainEvent(changesNeeded, "Changes Needed")
}

package "Publication Flow" {
    Command(approve, "Approve")
    DomainEvent(approved, "Approved")
    Command(publish, "Publish")
    Policy(pubRules, "Publication Rules")
    DomainEvent(published, "Published")
    ExternalSystem(notifier, "Notification System")
}

initArticle -right-> draftCreated
draftCreated -right-> addContent
addContent -right-> contentAdded
contentAdded -right-> addRegional
addRegional -right-> regionalAdded
regionalAdded -right-> submitReview
submitReview -right-> submitted
submitted -right-> review
review -right-> reviewed
reviewed -right-> approve
approve -right-> approved
approved -right-> publish
publish -right-> published
published -right-> notifier

requestChanges -up-> changesNeeded
changesNeeded -up-> addContent

@enduml
```
</details>

![](EventStorming/ProcessModeling.png)



## Архитектурные решения на уровне проектирования программного обеспечения(Software Design)

<details> 
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml SoftwareDesign

!define DomainEvent(name, label) rectangle "<color:black>label" as name #ffcc00 
!define Command(name, label) rectangle "<color:black>label" as name #66ccff
!define Policy(name, label) rectangle "<color:black>label" as name #cc99ff
!define Aggregate(name, label) rectangle "<color:black>label" as name #ffff99
!define ExternalSystem(name, label) rectangle "<color:black>label" as name #ffb3cc
!define ReadModel(name, label) rectangle "<color:black>label" as name #99ff99

left to right direction
title Event Storming - Software Design: Music Blog System
ExternalSystem(apiGateway, "API Gateway")

package "User Service" {
    Aggregate(userBC, "User Bounded Context")
    Command(userCommands, "User Commands")
    DomainEvent(userEvents, "User Events")
    Policy(userPolicies, "User Policies")
    ReadModel(userQueries, "User Queries")
}

package "Content Service" {
    Aggregate(contentBC, "Content Bounded Context")
    Command(contentCommands, "Content Commands")
    DomainEvent(contentEvents, "Content Events")
    Policy(contentPolicies, "Content Policies")
    ReadModel(contentQueries, "Content Queries")
}

package "Media Service" {
    Aggregate(mediaBC, "Media Bounded Context")
    Command(mediaCommands, "Media Commands")
    DomainEvent(mediaEvents, "Media Events")
    Policy(mediaPolicies, "Media Policies")
    ReadModel(mediaQueries, "Media Queries")
    ExternalSystem(storage, "Storage System")
}

ExternalSystem(messageBus, "Event Bus")

apiGateway -down-> userCommands
apiGateway -down-> contentCommands
apiGateway -down-> mediaCommands

userEvents -right-> messageBus
contentEvents -right-> messageBus
mediaEvents -right-> messageBus

messageBus -up-> userBC
messageBus -up-> contentBC
messageBus -up-> mediaBC

@enduml
```
</details>

![](EventStorming/SoftwareDesign.png)