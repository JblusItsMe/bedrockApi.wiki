```javascript
api.getPingId(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Ping id: ', result);
    }
});
```
```
Ping id:  Long { low: 326, high: 0, unsigned: false }
```