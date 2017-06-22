# Jak czytać?
 Interfejs servera jest podzielony na 2 sekcje (USER, HISTORY). Każda sekcja ma swoje metody przez które można się komunikować. Znacznik QUERRY oznacza parametry przekazywane przez adres gdzie każda zmienna jest reprezentowana jako $1, $2 itp., gdzie w praktyce są to zwykłe ciągi znaków np. $1 -> "Mikołaj". Znaczik BODY oznacza parametry przekazywane w ciele zapytania (metody typu POST). Znaczik HEADERS oznacza nagłówki przekazywane przez zapytanie, tutaj służy tylko do przesyłania tokena JWT.

 Dodatkowo zdefiniowane są obiekty JSON o ustalonej strukturze które się pojawiają w wielu metodach i są oznaczone znacznikiem [JSON]. Struktura tych JSON'ów jest opisana niżej.

# Metody
## USER
### Login
* Method: POST
* URL: /user/login
* BODY: login, password
* RETURN: body: {id: id_user, token: token}
### Register (Czeka na **develop**)
* Method: POST
* URL: /user/register
* BODY: login, password, first_name, last_name, e_mail
* RETURN: body: {status: "OK"}
* ALT. RETURN: body: {status: "ERROR", message: string} // gdy np. użytkownik już istnieje
### Data
* Method: GET
* URL: /user/data?id=$1
* QUERRY: id
* HEADERS: 'Authentication': token
* RETURN: User{JSON}

Przykład http://localhost:3001/user/data?id=0
### Friends
* Method: GET
* URL: /user/data?id=$1
* QUERRY: id
* HEADERS: 'Authentication': token
* RETURN: [User{JSON}]

Przykład http://localhost:3001/user/friends?id=0
## History
### Get history
* Method: GET
* URL: /history?id=$1
* QUERRY: id
* HEADERS: 'Authentication': token
* RETURN: [Record{JSON}]

Przykład http://localhost:3001/history?id=0
### Get last record
* Method: GET
* URL: /history/last?id=$1
* QUERRY: id
* HEADERS: 'Authentication': token
* RETURN: [Record{JSON}]

Przykład http://localhost:3001/history/last?id=0
# JSON
### User{JSON}
* id_user
* login
* password
* first_name
* last_name
* e_mail

Przykład {id_user: '0', login: 'moti', password: 'palka', first_name: 'Mikołaj', last_name: 'Pałka', e_mail: 'moti69@romeo.pl'}
### Record{JSON}
* id_record
* length
* time

Przykład {id_record: '0', length: '10', time: '10'}