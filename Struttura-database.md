- homes
  - $homeId
    - name
    - password
    - members
      - $memberId
        - name
        - password
        - age
        - gender
        - image
        - points
        - role
        - completed-task = [numero, da aggiornare "a mano" ogni volta]
        - (come completed-task per altri aggregati...)
        - achievements
          - $achievementId1: true
          - $achievementId2: true  

- achievements
  - $achievementId
    - name
    - description
    - image
    - (condition_to_unlock?)

- uncompleted-tasks
  - $taskId
    - name
    - description
    - points
    - deadline
    - assigned-user = $memberId/name oppure null
    - marked-as-completed = true / false
    
- completed-tasks
  - $taskId
    - name
    - description
    - points
    - deadline
    - assigned-user = $memberId/name (qui è impossibile che sia null)

- rewards
  - $rewardId
    - name
    - description
    - points
    - reservation = $memberId/name oppure null

- conversion-factor = [#punti per €]

- posts
  - $homeId
    - $audioPostId
      - filename (completo dalla root dello storage o parziale relativo alla cartella con $familyId?)
      - timestamp
      - author = $memberId/name
    - $imagePostId
      - filename (come sopra)
      - timestamp
      - author = $memberId/name
    - $textPostId
      - message
      - timestamp
      - author = $memberId/name (Nota: implica che ogni volta che un membro cambia nome bisogna aggiornare "a mano" tutti i "record" in cui compariva il nome vecchio)

