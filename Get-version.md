```javascript
api.getVersion(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Version: ', result);
    }
});
```
```
Version:  1.20.10
```