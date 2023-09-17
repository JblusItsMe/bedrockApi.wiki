```javascript
api.getServerId(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('Server id: ', result);
    }
});
```