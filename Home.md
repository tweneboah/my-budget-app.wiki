# 1. Server and DB Connection

## Configuring package.json
[Commit Link](https://github.com/tweneboah/iBudget-app/commit/4003c08f3564776a8e0764d0418dbf39df28d9eb)
```javascript
{
  "name": "ibudget-app",
  "version": "1.0.0",
  "description": "This app helps you to manage your your resources which uses modern technologies: React-Redux, Node JS, Express Js, Mongodb-Mongoose",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "server": "nodemon app.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/tweneboah/iBudget-app.git"
  },
  "keywords": [
    "Income",
    "Expenses"
  ],
  "author": "Emmanuel Tweneboah",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/tweneboah/iBudget-app/issues"
  },
  "homepage": "https://github.com/tweneboah/iBudget-app#readme",
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "express": "^4.17.1",
    "jsonwebtoken": "^8.5.1",
    "mongoose": "^5.6.3"
  }
}
```
# Sever and Mongodb Connection'

```javascript
const express = require('express');
const mongoose = require('mongoose');
const app = express();



mongoose.connect('mongodb://localhost/Budget-App', {
 useNewUrlParser: true,
 useCreateIndex: true
})
.then(() => console.log("DB Connected successfully"));

//MIDDLEWARE
app.use(express.json({ extended: false }));



//SERVER
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
   console.log(`The server has started on port ${PORT}`)
})
```