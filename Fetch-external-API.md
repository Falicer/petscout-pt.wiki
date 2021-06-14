![Node Fetch logo](https://repository-images.githubusercontent.com/29849956/ff287000-30dc-11ea-92f3-ac90e90eb823)

# What is Node Fetch?
Node Fetch is one of the most used tools to communicate with other websites. Basically, node fetch makes it possible to extract information from other websites and insert it on your own with minimal code. 

# Usage
Node fetch is a very broad code and can be used for a lot of useful results. In my case I used it for extracting random images from [https://source.unsplash.com/random](https://source.unsplash.com/random). This Unsplash tool redirects you to a random image every time you visit the website so when you fetch this URL with Node fetch you will fetch a random image every time. Now that you have a random image you need to process it and give it a location of course. Down here you can see my code and I'll explain every letter.

```js
//make a image for the user
fetch('https://source.unsplash.com/random')
    .then(res => {
        const dest = fs.createWriteStream('./public/images/animals/' + newUser._id + 'userimage.png');
        res.body.pipe(dest);
    });
```
so as you can see first we use the `fetch()` code in order to let node fetch do its magic and extract the image. after that something has to happen course so we use a `.then` in order to enable code when it works. It responds with a new const called dest (short for destination) and we call in the `fs` which stands for File System and is a native code for node. now we create an write stream in order to create a new wile which will be saved and named in `./public/images/animals/' + newUser._id + 'userimage.png` newUser._id of course referring to the specific id of the user so people won't have the same images. Last but not least we respond with the actual code that makes it all happen and that is the `res.body.pipe(dest)` response

# Alternatives
Ofcourse there are some alternatives for node fetch. For example, node is actually just an enhanced and shorter version of `XMLHttpRequest` in node js. You can use other modules like `axios` and `request` aswell but I used node fetch because this module is known the most and the more a module is known the more help you can get with it.

### _Topic worked on by Cesar van Hardeveld_