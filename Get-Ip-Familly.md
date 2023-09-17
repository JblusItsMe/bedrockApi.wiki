```javascript
api.getIpFamilly(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Ip Familly: ', result);
    }
});
```
```
Ip Familly:  IPv4
```