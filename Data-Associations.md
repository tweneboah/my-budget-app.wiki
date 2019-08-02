# Using Embeded Method
```javascript
var mongoose = require("mongoose");
mongoose.connect("mongodb://localhost/blog_demo");

// POST - title, content
var postSchema = new mongoose.Schema({
   title: String,
   content: String
});

var Post = mongoose.model("Post", postSchema);

// USER - email, name
var userSchema = new mongoose.Schema({
    email: String,
    name: String,
    posts: [postSchema]
});

var User = mongoose.model("User", userSchema);




// CREATING USERS WITHOUT POST

// var newUser = new User({
//     email: "hermione@hogwarts.edu",
//     name: "Hermione Granger"
// });



// newUser.save(function(err, user){
//   if(err){
//       console.log(err);
//   } else {
//       console.log(user);
//   }
// });


// CREATING POST WITHOUT USERS

// var newPost = new Post({
//     title: "Reflections on Apples",
//     content: "They are delicious"
// });


// newPost.save(function(err, post){
//     if(err){
//         console.log(err);
//     } else {
//         console.log(post);
//     }
// });



//===========================

// EMBEDED METHOD


// 1. Create the user sample. Don't save the user yet

var newUser = new User({
    email: "emma@gmail.com",
    name: "Emmanuel"
});


//2 . Take the user sample called newUser and use it's post property and push items into like so


newUser.posts.push({
    title: "Am now a developer 2 ",
    content: "JAVASCRIPT FULLSTACK! 2"
});

//save the user 

// newUser.save(function(err, user){
//   if(err){
//       console.log(err);
//   } else {
//       console.log(user);
//   }
// });

// var newPost = new Post({
//     title: "Reflections on Apples",
//     content: "They are delicious"
// });

// newPost.save(function(err, post){
//     if(err){
//         console.log(err);
//     } else {
//         console.log(post);
//     }
// });

// FIND USER AND CREATE POST

User.findOne({name: "Hermione Granger3"}, function(err, user){
    if(!user){
       return  console.log('No user found ');
    } else {
        user.posts.push({
            title: "3 Things I really hate",
            content: "Voldemort.  Voldemort. Voldemort"
        });
        user.save(function(err, user){
            if(err){
                console.log(err);
            } else {
                console.log(user);
            }
        });
    }
});


```

# Using Referencing method

```javascript
var mongoose = require("mongoose");
mongoose.connect("mongodb://localhost/blog_demo_2");


//Reference method we are storing only the ids of the post and the id represent each post


// POST - title, content
var postSchema = new mongoose.Schema({
 title: String,
 content: String
});


var Post = mongoose.model("Post", postSchema);

// USER - email, name
var userSchema = new mongoose.Schema({
  email: String,
  name: String,
  posts: [
   {
    type: mongoose.Schema.Types.ObjectId, //This is standard
    ref: 'Post' //Post model
   }
  ]
  
});
var User = mongoose.model("User", userSchema);


// User.create({
//     email: "bob@gmail.com",
//     name: "Bob Belcher"
// });


// Post.create({
//  title: "How to cook the best burger pt. 4",
//  content: "AKLSJDLAKSJD"
// }, function(err, post) {
//   console.log(post)
// })

// Post.create({
//  title: "How to cook the best burger pt. 4",
//  content: "AKLSJDLAKSJD"
// }, function(err, post){
//    User.findOne({email: "bob@gmail.com"}, function(err, foundUser){
//        if(err){
//            console.log(err);
//        } else {
//            foundUser.posts.push(post);
//            foundUser.save(function(err, data){
//                if(err){
//                    console.log(err);
//                } else {
//                    console.log(data);
//                }
//            });
//        }
//    });
// });

// Find user
// find all posts for that user

User.findOne({email: "bob@gmail.com"}).populate("posts").exec(function(err, user){
 if(err){
     console.log(err);
 } else {
     console.log(user);
 }
});



```