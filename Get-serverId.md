```javascript
api.getServerId(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Server id: ', result);
    }
});
```
```
Server id:  Long { low: -89382458, high: -1889079663, unsigned: false }
```