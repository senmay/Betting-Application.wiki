After cloning repo you need to have profile set to "db".
### Creating admin user(first user is an admin)

POST - http://localhost:8080/user/admin  
header: login - anyString  

```json
{
  "email": "ddd@wp.pl",
  "username": "admin",
  "balance": 100.00
}
```

### Creating user (header must be username of an admin)
POST - http://localhost:8080/user/admin  
header: login - admin  

```json
{
  "email": "ddd@wp.pl",
  "username": "user",
  "balance": 100.00
}
```

### Getting users from database (just for confirmation)
GET - http://localhost:8080/user

### Creating team (only admin can create teams)
POST - http://localhost:8080/team  
header: login - admin  

```json
{
  "name": "wisla"
}
```
### Creating team
POST - http://localhost:8080/team  
header: login - admin  

```json:
{
  "name": "legia"
}
```
### Creating match(only admin can create matches)
POST - http://localhost:8080/match  
header: login - admin  

```json
{
  "homeTeamId": 2,
  "awayTeamId": 1,
  "dateOfEvent": "2023-03-22T21:27:25.0000",
  "oddsForHomeTeam": 1.0,
  "oddsForDraw": 1.0,
  "oddsForAwayTeam": 1.0,
  "matchResultId": 0
}
```

### Get match
GET - http://localhost:8080/match

### Creating bet for user
POST - http://localhost:8080/bet  

```json:
{
  "matchId": 1,
  "userId": 1,
  "betType": "HOME_TEAM_WIN",
  "betAmount": 10
}
```

### Entering result of match(only admin can enter match result)
POST - http://localhost:8080/results  
header: login - admin  

```json:
{
  "matchId": 1,
  "team1Score": 2,
  "team2Score": 1
}
```
### Checking if balance is updated after entering match result
GET - http://localhost:8080/user









