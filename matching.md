![mathing image](https://www.jing.fm/clipimg/detail/188-1886907_valentines-day-banner-png-banner-valentines-day-png.png)

# Our purpose
At Petscout we want to find not only the perfect match for you but also the perfect match for your pet. this is why we try to match you on your own preference of pets. Unfortunately, we were not able to receive the `current user` But we still made it possible wot find the perfect match for you and your pet. it's as easy as signing yourself in into our database and clicking down below on the `dog` `cat` `bird` `bunny` or `hamster` button and instantly filter on every pet owner owning your favorite pet. 

#How it works
In order to filter on the users on the animal they own we first need to make the filter itself. This filter is made using a const that uses the js `.find` function to find the users owning the specific animal type. in this example the dog: 

```js
//dog filter
const findUsersDog = async (req, res) => {
  const data = await User.find({pet: 'dog'}, (error, data) => {
    if(error){
      console.log(error)
    }else{
      console.log(data)
    }
  }).lean()
  return data
}
```

Here we start with the const that filters dogs and start an `async` function. after this we make a new const called data that awaits the user info and filters it on only users that own dogs. After this if we were to console.log the data we would see all the dog owners `console.logged`. 

Now we need to make the specific dog matching URL and we send a router.get to '/matches-dog' here: 
```js
//Filter op dog pagina
router.get('/matches-dog', async (req, res) => {
  // Await getUsers() omdat je anders een promise terug krijgt.
  // console.log(await getUsers())
  return res.render('matches-dog', {
    users: await findUsersDog(),
    layout: 'index',
    css1: 'styles/main.css',
    css2:'styles/home.css'
  })
})
```

Basically, the code we use for this page is the exact same as the other pages. the only difference is that we wont give them the info of all the users but only the dog owning users using `users: await fundUsersDog` 