```js
//Populating the Comments reference is easy:
Blog.findOne({id: 1}).populate('comments').exec();

//Can also only populate with items filtered to your need:
Blog.findOne({id: 1}).populate('comments').where('date').isGreaterThan(Date.now - 10000).exec();

//Virtuals simulate a field that doesn't already exist... example:
blogSchema.virtual('author.first_name').get(function(){
  return this.author.split(' ')[0];
});

//... or
blogSchema.virtual('author.email').get(function(){
  return this.contact_email;
});

//we can of course also set setters
blogSchema.virtual('author.email').set(function(email){
  this.contact_email = email;
});

```
