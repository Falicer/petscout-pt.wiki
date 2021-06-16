[![Passport](http://www.passportjs.org/images/PassportJS.svg)](https://http://www.passportjs.org/)  

## What is Passportjs?
Passport is authentication middleware for Node.js. Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application. A comprehensive set of strategies support authentication using a username and password, Facebook, Twitter, and more.

## Why use Passportjs?
We wanted a register, login and dashboard function for our users. This is so they can make an account and login on this, to connect with other people. Of course when you want this kind of system, you want it to authenticate people by username and password. Thats why we choose Passport.

## How passport works
This is how you make a strategy for passport.
```js
const LocalStrategy = require('passport-local').Strategy;
```
First we want to see if there's a user in the database with the e-mail used to login
```
new LocalStrategy({ usernameField: 'email' }, (email, password, done) => {
            // Match User
            User.findOne({ email: email})
            .then(user => {
                if(!user) {
                    return done(null, false, { message: 'That email is not registered'});
                }
```
Since now we only checked for the email. We havent checked if the password is correct. In this bit of code we will do that. We also want to use bcrypt since the password in the database is hashed, and the password user submit is not hashed.
```
                // Match password
                bcrypt.compare(password, user.password, (err, isMatch) => {
                    if(err) throw err;

                    if(isMatch) {
                        return done(null, user);
                    } else {
                        return done(null, false, { message: 'Password incorrect' });
                    }
                });
            })
            .catch(err => console.log(err));
        })
    );
```
Afterwards you'll want to serialize and deserialize the user. 

_In a typical web application, the credentials used to authenticate a user will only be transmitted during the login request. If authentication succeeds, a session will be established and maintained via a cookie set in the user's browser._

_Each subsequent request will not contain credentials, but rather the unique cookie that identifies the session. In order to support login sessions, Passport will serialize and deserialize user instances to and from the session._

```
passport.serializeUser(function(user, done) {
  done(null, user.id);
});

passport.deserializeUser(function(id, done) {
  User.findById(id, function(err, user) {
    done(err, user);
  });
});
```

### Source
* [Passport Guide](http://www.passportjs.org/docs/configure/)  