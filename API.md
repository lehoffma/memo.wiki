## LoginServlet

Methode: `POST`

Url: `/api/login` 

Body: `{
   'email': <email>
   'password': <password>
}`

Returns on success: `HttpStatusCode 200, Body: {
   'id': UserID als int,
   'auth_token': Json Web Token/was auch immer wir am Ende benutzen
}`

Returns on failure: `HttpStatusCode 403, Body: {
   'id': null
}`


***

Methode: `POST`

Url: `/api/logout` 

Body: `{
   'auth_token': Json Web Token/was auch immer wir am Ende benutzen
}`

Returns on success: `HttpStatusCode 200, Body: {
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`

***

## EventServlet

Methode: `GET`

Url: `/api/event` 

Body: `{
   'id': event-ID (optional)
   'searchTerm': Sucheingabe (optional, default='')
   'type': Merch/Tour/Party enum (optional, default=ALL)
}`

Returns on success: `HttpStatusCode 200, Body: {
   'events': Array mit allen Events, die auf den searchTerm matchen 
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`


***


Methode: `POST`

Url: `/api/event` 

Body: `{
   'event': Event-Objekt als JSON
}`

Returns on success: `HttpStatusCode 201, Body: {
   'id': Die ID des neu angelegten oder geupdateten Event-Objekts
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`

***

Methode: `DELETE`

Url: `/api/event` 

Body: `{
   'id': Die ID des Event-Objekts
}`

Returns on success: `HttpStatusCode 200, Body: {
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`

## UserServlet

Methode: `GET`

Url: `/api/user` 

Params
   'id': user-ID (optional)
   'searchTerm': Sucheingabe (optional, default='')


Returns on success: `HttpStatusCode 200, Body: {
   'users': Array mit allen Usern, die auf den searchTerm matchen 
}`


Returns on failure: `HttpStatusCode 400, Body: {Bad ID Value
}`

Returns on failure: `HttpStatusCode 404, Body: {Not Found
}`

***

Methode: `POST`

Url: `/api/user` 

Body: `{
   'user': User-Objekt (JSON)
}`

Returns on success: `HttpStatusCode 201, Body: {
   'id': Die ID des neu angelegten Users
}`

Returns on failure: `HttpStatusCode 400, Body: {Email must not be empty
}`

Returns on failure: `HttpStatusCode 400, Body: {Email already taken
}`

Example body:

    {
	  "user": {
	    "id": 0,
	    "firstName": "Nils",
	    "surname": "Pöcking",
	    "gender": "male",
	    "birthDate": 776642400000,
	    "telephone": "+(49) 176 / 84 80 62 85",
	    "clubRole": "4",
	    "joinDate": 1407794400000,
	    "addresses": [
	      0,
	      1
	    ],
	    "permissions": {
	      "funds": 2,
	      "party": 2,
	      "user": 2,
	      "merch": 2,
	      "tour": 2,
	      "stock": 2,
	      "account": 3
	    },
	    "miles": 1337,
	    "email": "nils.poecing@hofgmagil.de",
	    "passwordHash": "tohuuihgrohujt0uiwe89jg7",
	    "isWoelfeClubMember": false,
	    "hasSeasonTicket": false,
	    "isStudent": true,
	    "hasDebitAuth": true,
	    "imagePath": "https://placekitten.com/504/504"
	  },
	  "profilePicture": null,
	  "paymentInfo": null
	}

***

Methode: `PUT`

Url: `/api/user` 

Body: `{
   'user': User-Objekt (JSON)
}`

Returns on success: `HttpStatusCode 200, Body: {
   'id': Die ID des geupdateten Users
}`

Returns on failure: `HttpStatusCode 400, Body: {Bad Data
}`

Returns on failure: `HttpStatusCode 404, Body: {Not Found
}`

***

Methode: `DELETE`

Url: `/api/user` 

Params: `{
   'id': Die ID des zu löschenden Users
}`

Returns on success: `HttpStatusCode 200, Body: {
}`


Returns on failure: `HttpStatusCode 400, Body: {Bad ID Value
}`

Returns on failure: `HttpStatusCode 404, Body: {Not Found
}`


## EntryServlet


Methode: `GET`

Url: `/api/entry` 

Body: `{
   'eventId': ID des Events, welches dem Posten zugewiesen ist (optional)
   'entryId': ID des Entries,
   'dateRange': {
       'minDate': Startdatum 
       'maxDate': Enddatum
   }
}`

Returns on success: `HttpStatusCode 200, Body: {
   'entries': Array mit allen Entry-Objekten, die auf die searchTerms matchen
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`

***

Methode: `POST`

Url: `/api/entry` 

Body: `{
   'entry': Entry-Objekt (JSON)
}`

Returns on success: `HttpStatusCode 200, Body: {
   'id': Die ID des neu angelegten oder geupdateten Entry-Objektes
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`

***


Methode: `DELETE`

Url: `/api/entry` 

Body: `{
   'id': Die ID des zu löschenden Entries
}`

Returns on success: `HttpStatusCode 200, Body: {
}`

Returns on failure: `HttpStatusCode 404, Body: {
}`