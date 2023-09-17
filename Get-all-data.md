* Get all data:
```javascript
api.ping(ip, port, function(err, res) {
    if(err) {
        console.error(err); // Send error
    } else {
        console.log(res); // Return JSON
    }
});
```