# transwarp (WIP)

ORM/ODM for Node.js.


## Database

```js
const db = new Database({ driver, dialect, dsn })

db.select('name', 'age').from('users').find()
// => SELECT name, age FROM users;

db.from('users').where('name', 'Spock').find()
// => SELECT * FROM users WHERE name = 'Spock';

db.select('id', 'name', 'age')
  .where('age', '>', 20)
  .limit(20).skip(10)
  .sort('id')
  .from('users')
  .find()
// => SELECT id, name, age FROM users WHERE age > 20 ORDER BY id DESC LIMIT 20 OFFSET 20;

db.from('users')
  .in('id', [1, 2, 3])
  .notin('id', [4, 5, 6])
  .find()
// => SELECT * FROM users WHERE id IN (1, 2, 3) AND id NOT IN (4, 5, 6);

```

## Model

#### Defines Models

```js

class User extends Model {

  // User's Schema
  static schema = {

    id: {
      type:     'integer'
    },

    age:        'integer',
    username:   'string',

    createdAt:  'date',
    updatedAt:  'date',
    deletedAt:  'date'
  }

}

class Post extends Model {

  // Post's Schema
  static schema = {

    id: {
      type:     'integer'
    },

    // One-To-One
    user: User,

    createdAt:  'date',
    updatedAt:  'date',
    deletedAt:  'date'

  }

}

```

### Creates an instance of Model

```js

var spock = new User({
  name: 'Spock',
  age:  2337
})

```

### Basics CRUD


```js

spock.delete()

User.destory(spock)

User.destory(1) // By Primary Key
```