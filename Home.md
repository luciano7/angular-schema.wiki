## Usage

### Model Declaration

```js
var blogSchema = new AngularSchema({
  id:  AngularSchema.Types.ObjectId,
  url:  String,
  title:  {
    type: String,
    description: 'Blog entry title',
    required: true, 
    maxlength: 32 
  },
  author: String,
  contact_email: {
    type: AngularSchema.Types.Email,
    description: 'Blog entry author contact email'
  },
  body:   {
    type: String,
    description: 'Blog entry text',
    maxlength: 1024
  },
  comments: [{
    type: AngularSchema.Types.Reference, 
    description: 'Contains all the comments for this entry',
    ref: {
      schema: 'Comments',
      params: {'blog_id': '@id'}
    }
  }],
  date: {
    description: 'Creation date',
    type: Date, 
    defaults: Date.now
  },
  hidden: Boolean,
  likes: Number
});

//Attaches the Schema to an endpoint
var Blog = ResourceModel('Blog', 'http://example.com/blogs/:id', blogSchema);
```

Executing gets, queries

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

Saving, updating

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

references, virtuals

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

### Validation, Middleware

```js
//Validators are mostly done at the SchemaType but additional validation can be attached to the Schema
var blogSchema = new AngularSchema({
  id:  AngularSchema.Types.Primary,
  message:  {
    type: String,
    description: 'Blog entry',
    validate: {
      validator: function(value) {
        return value.length > 10;
      },
      message: 'Blog entry needs to be longer than 10 characters.';
    }
  }
});

//SchemaType validation for the String type can only allow values in the enum
blogSchema.add('status', {
  type: String,
  choices: ['active', 'inactive'],
  description: 'status of this post'
});
//or
blogSchema.add('pizza', {
  type: String,
  choices: {
    cheese: 'Cheese', 
    meat_lovers: 'Meat Lovers',
    vegan: 'Vegan'
  },
  description: 'kind of pizza'
});

//Middleware inject functionality at a certain point of the chain
blogSchema.pre('save', function(next){
  this.likes++;
  next();
});

blogSchema.post('remove', function(next){
  delete this.comments;
  next();
});
```

### More Configuration

```js
 
```

