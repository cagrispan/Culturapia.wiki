Welcome to the Culturapia - API wiki!

Here you can check all the services provided by the API with expected requests and responses.

## Available Routes

### Auth
```js
server.post('/auth') //return token
```

### User
```js
server.get('/users/:id') //return user
server.put('/users/:id') //create or update user
```

### User Bands
```js
server.get('/users/:id/bands') //return band array
server.post('/users/:id/bands') //create band
server.put('/users/:id/bands/:id') //update band
```

### User Band Images
```js
server.get('/users/:id/bands/:id/images') //return bands array
server.post('/users/:id/bands/:id/images') //create band
server.put('/users/:id/bands/:id/images/:id') //update band
```

### User Band Audios
```js
server.get('/users/:id/bands/:id/audios') //return bands array
server.post('/users/:id/bands/:id/audios') //create band
server.put('/users/:id/bands/:id/audios/:id') //update band
```

### User Band Videos
```js
server.get('/users/:id/bands/:id/videos') //return bands array
server.post('/users/:id/bands/:id/videos') //create band
server.put('/users/:id/bands/:id/videos/:id') //update band
```

### User Band Notices
```js
server.get('/users/:id/bands/:id/notices') //return bands array
server.post('/users/:id/bands/:id/notices') //create band
server.put('/users/:id/bands/:id/notices/:id') //update band
```

### User Band Admins
```js
server.get('/users/:id/bands/:id/admins') //return bands array
server.post('/users/:id/bands/:id/admins') //create band
server.put('/users/:id/bands/:id/admins/:id') //update band
```

### User Band Styles
```js
server.get('/users/:id/bands/:id/styles') //return bands array
server.post('/users/:id/bands/:id/styles') //create band
server.put('/users/:id/bands/:id/styles/:id') //update band
```

### User Band Members
```js
server.get('/users/:id/bands/:id/members') //return bands array
server.post('/users/:id/bands/:id/members') //create band
server.put('/users/:id/bands/:id/members/:id') //update band
```

### User Band Admins
```js
server.get('/users/:id/bands/:id/admins') //return bands array
server.post('/users/:id/bands/:id/admins') //create band
server.put('/users/:id/bands/:id/admins/:id') //update band
```
