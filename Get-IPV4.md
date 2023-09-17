```javascript
api.getIp(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Ip: ', result);
    }
});
```
```
Ip:  144.76.82.180
```