## Heroku
[![Heroku](https://camo.githubusercontent.com/065f065d12a6ba6b2cfcff767aaafd438a7ed5ae615e3ac39051c022cebaa698/68747470733a2f2f63646e2e776f726c64766563746f726c6f676f2e636f6d2f6c6f676f732f6865726f6b752d312e737667)](https://www.heroku.com/)  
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