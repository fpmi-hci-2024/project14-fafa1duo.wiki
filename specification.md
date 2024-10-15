<div hidden>

@startuml
left to right direction
actor "Music Listener" as ml
rectangle MusicPlatform {
  usecase "Listen to Music" as UC1
  usecase "Create Playlist" as UC2
  usecase "Share Music" as UC3
}
ml --> UC1
ml --> UC2
ml --> UC3
@enduml


</div>
