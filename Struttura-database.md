- homes
  - $homeName
    - name
    - password
    - conversion-factor = [#punti per €]

- families (home-users)
  - $homeName1
    - $uid1 (Oggetto "Member" -->)
      - nickname = $nickname1
      - points = [#punti]
      - (tutti gli altri dati dell'utente "casa-dependent"...)
      - completed-tasks = [numero, da aggiornare "a mano" ogni volta]
      - (come completed-tasks per altri aggregati...)
      - achievements
        - $achievementId1: true
        - $achievementId2: true

- user-homes
  - $uid1 (Oggetto "UserHome" -->)
    - $homename1
      - homeName = $homeName1
      - role = [ruolo di $uid1 nella casa $homeName1]

- users
    - $uid
      - email (presa da Auth)
      - password (presa da Auth)
      - age
      - gender
      - image
      - (tutti gli altri dati dell'utente "casa-independent"...)

- achievements
  - $achievementId
    - name
    - description
    - image
    - (condition_to_unlock?)

- uncompleted-tasks
  - $homeName1
    - $taskId
      - name
      - description
      - points
      - deadline
      - assigned-user = $memberId/name oppure null
      - marked-as-completed = true / false
    
- completed-tasks
  - $homeName1
    - $taskId
      - name
      - description
      - points
      - deadline
      - assigned-user = $memberId/name (qui è impossibile che sia null)

- rewards
  - $homeName1
    - $rewardId
      - name
      - description
      - points
      - reservation = $memberId/name oppure null

- posts
  - $homeName1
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

