```js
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
