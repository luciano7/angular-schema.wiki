```js
var myEntry = new Blog({author: 'Luciano'});
myEntry.body = 'This is the blog entry';

//no $ business by default - the model will block a user from creating a field named `save`.
//Otherwise if configured it will add a prefix.
myEntry.save();

//Can always also do:
Blog.save(myEntry);

//Can update references just by calling save on those objects
myEntry.comments[0].save();

//No comments yet? No worries, the array works still
myEntry.comments.push({contents: 'abc', author: 'Emilio'});
myEntry.comments.push({contents: 'def', author: 'Rafael'});
//.save() knows these two were pushed in and will create both their entries if possible.
myEntry.comments.save();

//.save tries to determine if it should POST or PATCH by itself (depending if object exists or not) - this can be done manually as well
myEntry.create() //POSTS
myEntry.update() //PATCH

```