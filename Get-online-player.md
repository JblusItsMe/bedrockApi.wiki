```javascript
api.getOnline(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Online Players: ', result);
    }
});
```
```
Online Players:  873
```