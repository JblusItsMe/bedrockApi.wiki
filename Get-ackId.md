* Get ackID:
```javascript
api.getAckId(ip, port, function(error, result) {
    if(error) {
        console.error('Error: ', error);
    } else {
        console.log('AckID: ', result);
    }
});
```