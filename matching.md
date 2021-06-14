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