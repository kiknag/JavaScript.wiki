![mongoose](http://2.bp.blogspot.com/-EJti66jdidA/U1e6M_j2XsI/AAAAAAAAA2Y/j9lrNECjEqA/s1600/title.png)
## Defining Schema
```javascript
const mongoose = require('mongoose');

//Defining mongoose schema
module.exports = new mongoose.Schema({
	name: {
		type: String,
		required: true
	},
	email: {
		type: String,
		required: true,
		match: /.+@.+\..+/,
		lowercase: true
	},
	loggedInCount: {
		type: Number,
		default: 0
	}
});
```

## Connecting Mongodb with Mongoose
```javascript
const mongoose = require('mongoose');
var schema = require('./schema');

mongoose.connect('mongodb://localhost:27017/test');

//Parameters are: model name, schema, collection name
var User = mongoose.model('User', schema, 'users');

var user = new User({
	name: 'George Kiknadze',
	email: 'g.kiknadze@hotmail.com'
});

user.save(function(err) {
	if(err) {
		console.log(err);
		process.exit(1);
	}

	User.find({email: 'g.kiknadze@hotmail.com'}, function(err, docs) {
		if(err) {
			console.log(err);
			process.exit(1);
		}
		console.log(require('util').inspect(docs));
		process.exit(0);
	});
});
```