* Get clean name
```javascript
api.getCleanName(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Clean Name: ', result);
    }
});
```