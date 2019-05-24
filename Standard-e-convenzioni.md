Nomi delle chiavi usate per gli Intent:  
da salvare nell'Activity CHIAMATA con nome "`EXTRA_NOMEDELLACHIAVE`" (per es: `EXTRA_ORIGIN`) e valore "`nomeDellaChiave`" (in camel-case) (per es: `origin`)  
**Caso particolare:** per le activity chiamate con `startActivityForResult` che devono restituire qualcosa, mettere l'EXTRA nell'activity che ha il metodo `onActivityResult` (perché è lì che bisogna fare `getExtra`, così è consistente con sopra)

Valori usati per gli Intent (se serve recuperarlo nel chiamato per qualche motivo):  
da salvare nell'Activity CHIAMANTE con nome che dipende da cos'è il valore passato (per es: `ACTIVITY_NAME`)

Nomi dei campi del db:  
da salvare nella classe utilizzata apposta per le info di firebase (TBA)