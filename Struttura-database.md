- homes
  - $homeName
    - name
    - password
    - members = [# di membri]
    - conversion-factor = [#punti per €]

- home-users
  - $homeName1
    - $uid1
      - nickname = $nickname1
      - points = [#punti]
      - total-earned-points = [#punti totali dal day one]
      - role = [ruolo di $uid1 nella casa $homeName1]
      - completed-tasks = [numero, da aggiornare "a mano" ogni volta]
      - claimed-rewards = [numero]
      - earned-money = [numero]
      - text-posts = [numero]
      - audio-posts = [numero]
      - image-posts = [numero]
      - rejected-tasks = [numero]
      - unlocked-achievements = [numero]

- user-achievements
  - $homename1
    - $uid1
      - $achievementId1
        - name
        - description
        - image
      - $achievementId2: true

- user-homes
  - $uid1
    - $homename1
      - homeName = $homeName1
      - role = [ruolo di $uid1 nella casa $homeName1]
      - members = [# membri della casa]

- users
    - $uid
      - email (presa da Auth)
      - password (presa da Auth)
      - name
      - birthdate
      - gender
      - image

- achievements
  - $achievementId
    - name
    - description
    - image
    - unlock-attribute = [nome del campo del db di home-users usato per il confronto]
    - unlock-operator = [operatore per il confronto (stringa, ad es. ">=")]
    - unlock-value = [valore predefinito da usare per il confronto]

- uncompleted-tasks
  - $homeName1
    - $taskId
      - name
      - description
      - points
      - creation-date
      - assigned-user = $memberId/name oppure null
      - marked-as-completed = true / false
    
- completed-tasks
  - $homeName1
    - $taskId
      - name
      - last-description
      - last-points
      - last-completion-date

- completions
  - $homename1
    - $taskId (stesso di completed-task)
      - user = $username
      - points = [# punti ottenuti]
      - timestamp = [timestamp del momento del completamento]

- rewards
  - $homeName1
    - $rewardId
      - name
      - description
      - points
      - reservation-id = $memberId oppure null
      - reservation-name = $memberName oppure null

- posts
  - $homeName1
    - $audioPostId
      - type = [AUDIO_POST]
      - content (completo dalla root dello storage o parziale relativo alla cartella con $familyId?)
      - timestamp
      - author = $memberId/name
    - $imagePostId
      - type = [IMAGE_POST]
      - content (come sopra)
      - timestamp
      - author = $memberId/name
    - $textPostId
      - type = [TEXT_POST]
      - content (qui non è un filename ma proprio il messaggio di testo)
      - timestamp
      - author = $memberId/name (Nota: implica che ogni volta che un membro cambia nome bisogna aggiornare "a mano" tutti i "record" in cui compariva il nome vecchio)

