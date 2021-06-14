## Handlebars
[![Handlebars](https://i0.wp.com/blog.fossasia.org/wp-content/uploads/2017/07/handlebars-js.png?fit=500%2C500&ssl=1)](https://handlebarsjs.com/)  
For Petscout we use the templating engine handlebars, handlebars helps you build semantic templates with no frustration, it's largely compatible with mustache templates and it's even interchangeable. The templates are compiled in JavaScript functions which makes the execution faster than most template engines.

### Works great in these editors
* Atom
* VSCode
* Any editor with a terminal for fast use!  

Can be used in editors without a terminal but you would need a terminal program for optimal useage.

For example when you're building a page or partial you can use
```hbs
<p>{{firstName}} is a nice person.</p>
```
In your html page, then when you put give that variable an value for example when rendering a page for example /logged-in you can do:
```js
return res.render('logged-in', {
    firstName: 'Julias'
  })
```
now when you load up the page it will now show up as
```js
Julias is a nice person.
```

### Sources
[Handlebars guide](https://handlebarsjs.com/guide/)