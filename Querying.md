### Fetching/Querying Data

Data can be queried the standard $resource way

```js
Blog.query({author: 'Douglas Adams'})
    .$promise
    .then(function(blogEntries){
      console.log(blogEntries);
    });

Blog.query({id: 1})
    .$promise
    .then(function(blogEntries){
      console.log(blogEntries);
    });
```

Or with QueryBuilder:

```js
//exec() takes the settings of all methods before it and creates a promise that is resolved once the request passes validation and comes back from server.
Blog.find({author: 'Douglas Adams'})
    .exec()
    .then(function(blogEntries){
      console.log(blogEntries);
    });

//Query building friendly syntax
Blog.find()
    .where('name').isNot('Douglas Adams')
    .and('title').exists()
    .exec();
    
//Passing a function to exec uses callback mode instead.
Blog.find({hidden: false})
    .exec(function(blogEntries){
      console.log(blogEntries);
    });
```