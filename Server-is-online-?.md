```javascript
api.isOnline(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Is online? ', result);
    }
});
```
```
Is online?  true
```