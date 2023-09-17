* Get max player online:
```javascript
api.getMaxOnline(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Max Players: ', result);
    }
});
```