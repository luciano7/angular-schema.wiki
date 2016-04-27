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
