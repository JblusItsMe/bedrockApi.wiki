```javascript
api.getGame(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Game: ', result);
    }
});
```
```
Game:  MCPE
```