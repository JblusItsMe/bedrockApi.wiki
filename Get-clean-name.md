```javascript
api.getCleanName(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Clean Name: ', result);
    }
});
```
```
Clean Name:  NG: Play Now!
```