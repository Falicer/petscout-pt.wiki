## Backend Topic: Implement Continuous Integration (deployment)
[![Heroku](https://camo.githubusercontent.com/065f065d12a6ba6b2cfcff767aaafd438a7ed5ae615e3ac39051c022cebaa698/68747470733a2f2f63646e2e776f726c64766563746f726c6f676f2e636f6d2f6c6f676f732f6865726f6b752d312e737667)](https://www.heroku.com/)  
### Why Heroku?
For the deployment of Petscout we used Heroku, this was recommended by one of the "student-assistants" since it was easy to use and free. We tried it and we haven't changed ever since.

### Heroku Setup
When you open Heroku you can create an app:

![Heroku setup](https://i.gyazo.com/a6783bc7aa40a48a220fbdfed16b55b5.png)

After doing that in the tab **Deploy** you can let Heroku connect with your git and deploy a project you're in, I would recommend turning on auto deployment.
Once it's all setup and done it would look like:
![Heroku deploy setup](https://i.gyazo.com/6e59a37f1aa6afd76350bafd8ccb3f49.png)

### Config Variables
Heroku would need some config variables for example if you wanna connect to your database, in **settings** you can set these up like this:
![Config variables](https://i.gyazo.com/5cf6f3a3117f05e8f417443b9a4fd4f3.png)

### Heroku in code
Heroku runs pretty automatic once you got it installed but just to be sure put in a script in package.js so it auto runs when it deploys for example:
```js
"scripts": {
        "dev": "nodemon server.js"
    }
```
This will let it run the server with nodemen.

### _Topic worked by Raekwon Gerold_
### Sources
* [Heroku Documentation](https://devcenter.heroku.com/)
* [Short video about Node.js and Heroku](https://www.youtube.com/watch?v=MxfxiR8TVNU)
* Student assistants