Welcome to the ajedrez wiki!

Aquí está la documentación de mi api:

== Especificació ==

{| border="1" class="wikitable" style="border-collapse:collapse;"
|+ API
! Endpoint
! IN (GET o POST+JSON)
! OUT (JSON)
|-
| /partida
| ''pid'': id de partida (GET)
| ''status'': ok/error<br>''msg'': detalls del error<br>''partida'': totes les dades de la partida
|-
| /en_espera
| 
| ''status'': ok/error<br>''msg'': detalls del error<br>''usuaris'': [] array d'usuaris en espera
|-
| /juga
| ''uid_adversari'': uid de la persona amb qui ens volem enfrontar<br>''uid_usuari'': la nostra uid
| ''status'': ok/error<br>''msg'': detalls del error<br>''partida'': totes les dades de la partida
|-
| /login
| ''nick'': pseudònim de l'usuari<br>''email'': adreça electrònica
| ''status'': ok/error<br>''msg'': detalls del error<br>''uid'': identificador d'usuari
|-
| /mou
| ''uid'': usuari<br>''pid'': id de partida<br>''fila_inici''<br>''col_inici''<br>''fila_dst''<br>''col_dst''
| ''status'': ok/error<br>''msg'': detalls del error<br>''partida'': totes les dades de la partida
|}

<br>