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
