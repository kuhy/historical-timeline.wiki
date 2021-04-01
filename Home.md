* Use-case diagram
  #+BEGIN_SRC plantuml :file images/use-case_diagram.svg :exports results
  left to right direction

  actor Student
  actor Teacher

  Student --> (add comment to timeline)
  Student --> (search among all events)

  Student --> (login)
  Student --> (logout)
  Student --> (register)
  Student --> (view timeline)
  Student --> (view study group)

  Teacher --> (login)
  Teacher --> (logout)
  Teacher --> (register)
  Teacher --> (view timeline)
  Teacher --> (view study group)

  Teacher --> (create event)
  Teacher --> (create timeline)
  Teacher --> (create study group)

  Teacher --> (add event to timeline)
  Teacher --> (add timeline to study group)
  Teacher --> (enroll student to study group)
  #+END_SRC

  #+RESULTS:
  [[file:images/use-case_diagram.svg]]
* Class diagram
  #+BEGIN_SRC plantuml :file images/class_diagram.svg :exports results
  class HistoricalEvent {
    name: String
    description: String
    data: LocalDate
    location: String
    image: Image
  }

  class HistoricalTimeline {
    name: String
  }

  HistoricalTimeline "1" *-- "*" HistoricalEvent

  class StudyGroup {
    name: String
  }

  StudyGroup "1" *-- "*" HistoricalTimeline

  class Teacher {
    firstName: String
    lastName: String
    username: String
    hashedPassword: int
  }

  Teacher "1" *-- "*" StudyGroup


  class Student {
    firstName: String
    lastName: String
    username: String
    hashedPassword: int
  }

  Student "*" o--o "*" StudyGroup

  class Comment {
    text: String
  }

  HistoricalTimeline "1" *-- "*" Comment
  Comment "*" o-- "1" Student
  #+END_SRC

  #+RESULTS:
  [[file:images/class_diagram.svg]]
