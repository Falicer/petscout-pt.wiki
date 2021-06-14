## MongoDB
[![MongoDB](https://nakedsecurity.sophos.com/wp-content/uploads/sites/2/2017/01/mongodb.png?w=775)](https://www.mongodb.com/)  
For Petscout we use MongoDB as our database we connect with it by using the NPM package [Mongoose](https://www.npmjs.com/package/mongoose), because it is a cross-platform document-oriented database program. Making your first database was free which was a nice option for us and the javascript query usage that's possible was also a nice addition which blended well with our template engine.

### Database Collection
We only use 1 collection named Users here we save the users registrated and it's setup like this:
![User collection](https://i.gyazo.com/54e8852b5fc3d3a14502e50f27f21a80.png)

### Database Acces
So far we have only 1 database acces which is Falicer, this is all that we needed:

![Database Acces](https://i.gyazo.com/04fcbdea5af5664b7c5e773596b22815.png)
Using mongodb+srv://[database_user]:[database_pw]@[database_name].ftuuw.mongodb.net/test in code you can make a connection to the database.

### Network Acces
For the network acces we made it so that everyone can acces it, security wise this is bad, but since this database does not have any personal data it's mostly safe.
![Network Acces](https://i.gyazo.com/9ef9a1377b59a3ffc8daeb41d65a0676.png)

### In the code
In the code you call mongoose like this:
```js
const mongoose = require('mongoose')`
// You call up the schematics like so
const userSchema = require('../schema/user.schema')
const User = mongoose.model('users', userSchema)
```
You can now for example load in the users like this:
```js
const getUsers = async () => {
  const data = await User.find().lean()
  return data
}
```
Or save data from a form into the database like this:
```js
// Maak een user variable aan met het model.
let newUser = new User({
  username: req.body.username,
  email: req.body.email,
  password: req.body.password,
  pet: req.body.petChoice,
  acces: "user"
})
// Sla het op, check als er een error is en return deze indien geval is.
newUser.save((err) => {
  console.log(`saved ${newUser}`)
  if(err) return console.log(err)
})
```

### Sources
* [MongoDB Starter Guide](https://docs.mongodb.com/guides/)
* [Mongoose Guide](https://mongoosejs.com/docs/guide.html)