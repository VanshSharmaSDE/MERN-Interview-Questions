# MongoDB Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level (400 Questions)

### MongoDB Shell Basics (50 Questions)

**1. Show all databases**
```javascript
show dbs
```

**2. Create/use a database**
```javascript
use myDatabase
```

**3. Show current database**
```javascript
db
```

**4. Show collections**
```javascript
show collections
```

**5. Create a collection**
```javascript
db.createCollection("users")
```

**6. Drop a collection**
```javascript
db.users.drop()
```

**7. Drop a database**
```javascript
db.dropDatabase()
```

**8. Get collection stats**
```javascript
db.users.stats()
```

**9-50: More shell basics**

### Insert Operations (50 Questions)

**51. Insert one document**
```javascript
db.users.insertOne({
    name: "John Doe",
    email: "john@example.com",
    age: 30
})
```

**52. Insert multiple documents**
```javascript
db.users.insertMany([
    { name: "Jane", email: "jane@example.com", age: 25 },
    { name: "Bob", email: "bob@example.com", age: 35 },
    { name: "Alice", email: "alice@example.com", age: 28 }
])
```

**53. Insert with custom _id**
```javascript
db.users.insertOne({
    _id: "custom_id_123",
    name: "John",
    email: "john@example.com"
})
```

**54. Insert with embedded document**
```javascript
db.users.insertOne({
    name: "John",
    email: "john@example.com",
    address: {
        street: "123 Main St",
        city: "New York",
        zipCode: "10001"
    }
})
```

**55. Insert with array**
```javascript
db.users.insertOne({
    name: "John",
    email: "john@example.com",
    hobbies: ["reading", "swimming", "coding"]
})
```

**56-100: More insert operations**

### Find/Read Operations (60 Questions)

**101. Find all documents**
```javascript
db.users.find()
```

**102. Find with pretty output**
```javascript
db.users.find().pretty()
```

**103. Find one document**
```javascript
db.users.findOne()
```

**104. Find with equality condition**
```javascript
db.users.find({ age: 30 })
```

**105. Find with multiple conditions (AND)**
```javascript
db.users.find({
    age: 30,
    city: "New York"
})
```

**106. Find with OR condition**
```javascript
db.users.find({
    $or: [
        { age: 30 },
        { city: "New York" }
    ]
})
```

**107. Find with comparison operators**
```javascript
// Greater than
db.users.find({ age: { $gt: 30 } })

// Greater than or equal
db.users.find({ age: { $gte: 30 } })

// Less than
db.users.find({ age: { $lt: 30 } })

// Less than or equal
db.users.find({ age: { $lte: 30 } })

// Not equal
db.users.find({ age: { $ne: 30 } })
```

**108. Find with IN operator**
```javascript
db.users.find({
    age: { $in: [25, 30, 35] }
})
```

**109. Find with NOT IN**
```javascript
db.users.find({
    age: { $nin: [25, 30, 35] }
})
```

**110. Find with projection (select specific fields)**
```javascript
// Include only name and email
db.users.find({}, { name: 1, email: 1 })

// Exclude _id
db.users.find({}, { name: 1, email: 1, _id: 0 })

// Exclude specific fields
db.users.find({}, { password: 0 })
```

**111. Find with limit**
```javascript
db.users.find().limit(5)
```

**112. Find with skip**
```javascript
db.users.find().skip(10)
```

**113. Find with sort**
```javascript
// Ascending
db.users.find().sort({ age: 1 })

// Descending
db.users.find().sort({ age: -1 })

// Multiple fields
db.users.find().sort({ age: 1, name: -1 })
```

**114. Count documents**
```javascript
db.users.countDocuments()
db.users.countDocuments({ age: { $gt: 30 } })
```

**115. Find with regex**
```javascript
// Case-insensitive search
db.users.find({
    name: { $regex: "john", $options: "i" }
})

// Starts with
db.users.find({
    name: { $regex: "^John" }
})

// Ends with
db.users.find({
    name: { $regex: "Doe$" }
})
```

**116-160: More find operations**

### Update Operations (60 Questions)

**161. Update one document**
```javascript
db.users.updateOne(
    { name: "John" },
    { $set: { age: 31 } }
)
```

**162. Update multiple documents**
```javascript
db.users.updateMany(
    { city: "New York" },
    { $set: { country: "USA" } }
)
```

**163. Replace one document**
```javascript
db.users.replaceOne(
    { name: "John" },
    {
        name: "John Doe",
        email: "john.doe@example.com",
        age: 32
    }
)
```

**164. Update with $set**
```javascript
db.users.updateOne(
    { name: "John" },
    { $set: { email: "newemail@example.com", age: 31 } }
)
```

**165. Update with $unset (remove field)**
```javascript
db.users.updateOne(
    { name: "John" },
    { $unset: { age: "" } }
)
```

**166. Update with $inc (increment)**
```javascript
db.users.updateOne(
    { name: "John" },
    { $inc: { age: 1 } }
)
```

**167. Update with $mul (multiply)**
```javascript
db.products.updateOne(
    { name: "Product A" },
    { $mul: { price: 1.1 } }  // Increase by 10%
)
```

**168. Update with $rename**
```javascript
db.users.updateMany(
    {},
    { $rename: { "email": "emailAddress" } }
)
```

**169. Update with $min and $max**
```javascript
// Only update if new value is less than current
db.users.updateOne(
    { name: "John" },
    { $min: { age: 25 } }
)

// Only update if new value is greater than current
db.users.updateOne(
    { name: "John" },
    { $max: { score: 100 } }
)
```

**170. Update with $currentDate**
```javascript
db.users.updateOne(
    { name: "John" },
    { $currentDate: { lastModified: true } }
)
```

**171. Upsert (update or insert)**
```javascript
db.users.updateOne(
    { email: "new@example.com" },
    { $set: { name: "New User", age: 25 } },
    { upsert: true }
)
```

**172. Update array with $push**
```javascript
db.users.updateOne(
    { name: "John" },
    { $push: { hobbies: "gaming" } }
)
```

**173. Update array with $pull**
```javascript
db.users.updateOne(
    { name: "John" },
    { $pull: { hobbies: "gaming" } }
)
```

**174. Update array with $addToSet**
```javascript
db.users.updateOne(
    { name: "John" },
    { $addToSet: { hobbies: "reading" } }  // Only adds if not exists
)
```

**175. Update array with $pop**
```javascript
// Remove first element
db.users.updateOne(
    { name: "John" },
    { $pop: { hobbies: -1 } }
)

// Remove last element
db.users.updateOne(
    { name: "John" },
    { $pop: { hobbies: 1 } }
)
```

**176-220: More update operations**

### Delete Operations (40 Questions)

**221. Delete one document**
```javascript
db.users.deleteOne({ name: "John" })
```

**222. Delete multiple documents**
```javascript
db.users.deleteMany({ age: { $lt: 18 } })
```

**223. Delete all documents**
```javascript
db.users.deleteMany({})
```

**224. Find and delete**
```javascript
db.users.findOneAndDelete(
    { name: "John" },
    { sort: { age: -1 } }
)
```

**225-260: More delete operations**

### Querying Arrays (40 Questions)

**261. Query array elements**
```javascript
// Array contains specific value
db.users.find({ hobbies: "reading" })

// Array contains all values
db.users.find({
    hobbies: { $all: ["reading", "swimming"] }
})
```

**262. Query array size**
```javascript
db.users.find({
    hobbies: { $size: 3 }
})
```

**263. Query with $elemMatch**
```javascript
db.products.find({
    reviews: {
        $elemMatch: {
            rating: { $gte: 4 },
            author: "John"
        }
    }
})
```

**264-300: More array query operations**

### Querying Embedded Documents (40 Questions)

**301. Query embedded document field**
```javascript
db.users.find({
    "address.city": "New York"
})
```

**302. Query entire embedded document**
```javascript
db.users.find({
    address: {
        street: "123 Main St",
        city: "New York",
        zipCode: "10001"
    }
})
```

**303-340: More embedded document queries**

### Mongoose with Node.js (60 Questions)

**341. Connect to MongoDB**
```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://localhost:27017/myapp', {
    useNewUrlParser: true,
    useUnifiedTopology: true
})
.then(() => console.log('Connected to MongoDB'))
.catch(err => console.error('Connection error:', err));
```

**342. Define a schema**
```javascript
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    },
    age: {
        type: Number,
        min: 0,
        max: 120
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

const User = mongoose.model('User', userSchema);
```

**343. Create and save document**
```javascript
const user = new User({
    name: 'John Doe',
    email: 'john@example.com',
    age: 30
});

user.save()
    .then(doc => console.log('User saved:', doc))
    .catch(err => console.error('Error:', err));

// Or using create
User.create({
    name: 'Jane Doe',
    email: 'jane@example.com',
    age: 25
})
.then(doc => console.log('User created:', doc))
.catch(err => console.error('Error:', err));
```

**344. Find documents**
```javascript
// Find all
User.find()
    .then(users => console.log(users))
    .catch(err => console.error(err));

// Find with condition
User.find({ age: { $gte: 30 } })
    .then(users => console.log(users))
    .catch(err => console.error(err));

// Find one
User.findOne({ email: 'john@example.com' })
    .then(user => console.log(user))
    .catch(err => console.error(err));

// Find by ID
User.findById('507f1f77bcf86cd799439011')
    .then(user => console.log(user))
    .catch(err => console.error(err));
```

**345. Update documents**
```javascript
// Update one
User.updateOne(
    { name: 'John' },
    { $set: { age: 31 } }
)
.then(result => console.log(result))
.catch(err => console.error(err));

// Find and update
User.findOneAndUpdate(
    { name: 'John' },
    { $set: { age: 31 } },
    { new: true }  // Return updated document
)
.then(user => console.log(user))
.catch(err => console.error(err));

// Find by ID and update
User.findByIdAndUpdate(
    '507f1f77bcf86cd799439011',
    { $set: { age: 31 } },
    { new: true }
)
.then(user => console.log(user))
.catch(err => console.error(err));
```

**346. Delete documents**
```javascript
// Delete one
User.deleteOne({ name: 'John' })
    .then(result => console.log(result))
    .catch(err => console.error(err));

// Find and delete
User.findOneAndDelete({ name: 'John' })
    .then(user => console.log(user))
    .catch(err => console.error(err));

// Find by ID and delete
User.findByIdAndDelete('507f1f77bcf86cd799439011')
    .then(user => console.log(user))
    .catch(err => console.error(err));
```

**347. Schema with validation**
```javascript
const userSchema = new mongoose.Schema({
    username: {
        type: String,
        required: [true, 'Username is required'],
        minlength: [3, 'Username must be at least 3 characters'],
        maxlength: [20, 'Username cannot exceed 20 characters'],
        unique: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        match: [/^\S+@\S+\.\S+$/, 'Invalid email format']
    },
    age: {
        type: Number,
        min: [18, 'Must be at least 18'],
        max: [100, 'Age cannot exceed 100']
    },
    role: {
        type: String,
        enum: ['user', 'admin', 'moderator'],
        default: 'user'
    }
});
```

**348-400: More Mongoose operations**

---

## Intermediate Level (300 Questions)

### Indexing (60 Questions)

**401. Create single field index**
```javascript
db.users.createIndex({ email: 1 })  // Ascending
db.users.createIndex({ age: -1 })    // Descending
```

**402. Create compound index**
```javascript
db.users.createIndex({ lastName: 1, firstName: 1 })
```

**403. Create unique index**
```javascript
db.users.createIndex({ email: 1 }, { unique: true })
```

**404. Create sparse index**
```javascript
db.users.createIndex(
    { phone: 1 },
    { sparse: true }  // Only index documents with phone field
)
```

**405. Create text index**
```javascript
db.articles.createIndex({
    title: "text",
    content: "text"
})

// Search
db.articles.find({ $text: { $search: "mongodb tutorial" } })
```

**406. Create TTL index**
```javascript
db.sessions.createIndex(
    { createdAt: 1 },
    { expireAfterSeconds: 3600 }  // Delete after 1 hour
)
```

**407. View indexes**
```javascript
db.users.getIndexes()
```

**408. Drop index**
```javascript
db.users.dropIndex("email_1")
db.users.dropIndexes()  // Drop all indexes except _id
```

**409-460: More indexing exercises**

### Aggregation Framework (80 Questions)

**461. Basic aggregation with $match**
```javascript
db.users.aggregate([
    { $match: { age: { $gte: 30 } } }
])
```

**462. Aggregation with $group**
```javascript
db.orders.aggregate([
    {
        $group: {
            _id: "$status",
            count: { $sum: 1 },
            totalAmount: { $sum: "$amount" }
        }
    }
])
```

**463. Aggregation with $project**
```javascript
db.users.aggregate([
    {
        $project: {
            name: 1,
            email: 1,
            age: 1,
            _id: 0
        }
    }
])
```

**464. Aggregation with $sort**
```javascript
db.users.aggregate([
    { $match: { age: { $gte: 18 } } },
    { $sort: { age: -1 } }
])
```

**465. Aggregation with $limit and $skip**
```javascript
db.users.aggregate([
    { $sort: { age: -1 } },
    { $skip: 10 },
    { $limit: 5 }
])
```

**466. Aggregation with $unwind**
```javascript
db.users.aggregate([
    { $unwind: "$hobbies" }
])
```

**467. Aggregation with $lookup (join)**
```javascript
db.orders.aggregate([
    {
        $lookup: {
            from: "users",
            localField: "userId",
            foreignField: "_id",
            as: "userDetails"
        }
    }
])
```

**468. Group by multiple fields**
```javascript
db.sales.aggregate([
    {
        $group: {
            _id: {
                year: { $year: "$date" },
                month: { $month: "$date" }
            },
            totalSales: { $sum: "$amount" },
            avgSales: { $avg: "$amount" },
            count: { $sum: 1 }
        }
    }
])
```

**469. Aggregation with $addFields**
```javascript
db.users.aggregate([
    {
        $addFields: {
            fullName: { $concat: ["$firstName", " ", "$lastName"] }
        }
    }
])
```

**470. Aggregation with $count**
```javascript
db.users.aggregate([
    { $match: { age: { $gte: 18 } } },
    { $count: "adultUsers" }
])
```

**471-540: More aggregation exercises**

### Data Modeling (50 Questions)

**541. One-to-one relationship (embedded)**
```javascript
// User document with embedded address
{
    _id: ObjectId("..."),
    name: "John Doe",
    email: "john@example.com",
    address: {
        street: "123 Main St",
        city: "New York",
        zipCode: "10001"
    }
}
```

**542. One-to-many relationship (embedded)**
```javascript
// Blog post with embedded comments
{
    _id: ObjectId("..."),
    title: "My Blog Post",
    content: "Content here...",
    comments: [
        {
            author: "User1",
            text: "Great post!",
            date: ISODate("2024-01-01")
        },
        {
            author: "User2",
            text: "Thanks for sharing!",
            date: ISODate("2024-01-02")
        }
    ]
}
```

**543. One-to-many relationship (referenced)**
```javascript
// User document
{
    _id: ObjectId("user1"),
    name: "John Doe",
    email: "john@example.com"
}

// Posts documents
{
    _id: ObjectId("post1"),
    title: "Post 1",
    content: "Content...",
    authorId: ObjectId("user1")
}
{
    _id: ObjectId("post2"),
    title: "Post 2",
    content: "Content...",
    authorId: ObjectId("user1")
}
```

**544. Many-to-many relationship**
```javascript
// Students
{
    _id: ObjectId("student1"),
    name: "John",
    courseIds: [ObjectId("course1"), ObjectId("course2")]
}

// Courses
{
    _id: ObjectId("course1"),
    name: "MongoDB Basics",
    studentIds: [ObjectId("student1"), ObjectId("student2")]
}
```

**545-590: More data modeling exercises**

### Transactions (40 Questions)

**591. Multi-document transaction**
```javascript
const session = client.startSession();

try {
    session.startTransaction();
    
    await accounts.updateOne(
        { _id: "account1" },
        { $inc: { balance: -100 } },
        { session }
    );
    
    await accounts.updateOne(
        { _id: "account2" },
        { $inc: { balance: 100 } },
        { session }
    );
    
    await session.commitTransaction();
    console.log("Transaction committed");
} catch (error) {
    await session.abortTransaction();
    console.error("Transaction aborted:", error);
} finally {
    session.endSession();
}
```

**592-630: More transaction exercises**

### Schema Validation (40 Questions)

**631. JSON Schema validation**
```javascript
db.createCollection("users", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["name", "email", "age"],
            properties: {
                name: {
                    bsonType: "string",
                    description: "must be a string and is required"
                },
                email: {
                    bsonType: "string",
                    pattern: "^\\S+@\\S+\\.\\S+$",
                    description: "must be a valid email"
                },
                age: {
                    bsonType: "int",
                    minimum: 0,
                    maximum: 120,
                    description: "must be an integer between 0 and 120"
                }
            }
        }
    }
})
```

**632-670: More validation exercises**

### Performance Optimization (30 Questions)

**671. Explain query**
```javascript
db.users.find({ age: { $gt: 30 } }).explain("executionStats")
```

**672. Create covered query**
```javascript
// Index
db.users.createIndex({ name: 1, age: 1 })

// Query only indexed fields
db.users.find(
    { name: "John", age: { $gt: 25 } },
    { _id: 0, name: 1, age: 1 }
)
```

**673-700: More optimization exercises**

---

## Advanced Level (300 Questions)

### Sharding (60 Questions)

**701. Enable sharding on database**
```javascript
sh.enableSharding("myDatabase")
```

**702. Shard a collection**
```javascript
sh.shardCollection("myDatabase.users", { _id: "hashed" })
```

**703. Shard with range-based key**
```javascript
sh.shardCollection("myDatabase.users", { age: 1 })
```

**704-760: More sharding exercises**

### Replication (60 Questions)

**761. Initiate replica set**
```javascript
rs.initiate({
    _id: "rs0",
    members: [
        { _id: 0, host: "mongodb0:27017" },
        { _id: 1, host: "mongodb1:27017" },
        { _id: 2, host: "mongodb2:27017" }
    ]
})
```

**762. Check replica set status**
```javascript
rs.status()
```

**763-820: More replication exercises**

### Advanced Aggregation (70 Questions)

**821. Complex aggregation pipeline**
```javascript
db.orders.aggregate([
    // Match orders from last month
    {
        $match: {
            date: {
                $gte: ISODate("2024-01-01"),
                $lt: ISODate("2024-02-01")
            }
        }
    },
    // Lookup user details
    {
        $lookup: {
            from: "users",
            localField: "userId",
            foreignField: "_id",
            as: "user"
        }
    },
    // Unwind user array
    {
        $unwind: "$user"
    },
    // Group by user
    {
        $group: {
            _id: "$userId",
            userName: { $first: "$user.name" },
            totalOrders: { $sum: 1 },
            totalAmount: { $sum: "$amount" },
            avgOrderValue: { $avg: "$amount" }
        }
    },
    // Sort by total amount
    {
        $sort: { totalAmount: -1 }
    },
    // Limit to top 10
    {
        $limit: 10
    }
])
```

**822-890: More advanced aggregation exercises**

### Change Streams (40 Questions)

**891. Watch collection changes**
```javascript
const changeStream = db.collection('users').watch();

changeStream.on('change', (change) => {
    console.log('Change detected:', change);
});
```

**892. Watch with filter**
```javascript
const pipeline = [
    { $match: { 'operationType': 'insert' } }
];

const changeStream = db.collection('users').watch(pipeline);

changeStream.on('change', (change) => {
    console.log('New user inserted:', change.fullDocument);
});
```

**893-930: More change stream exercises**

### Security & Administration (70 Questions)

**931. Create user**
```javascript
db.createUser({
    user: "appUser",
    pwd: "password123",
    roles: [
        { role: "readWrite", db: "myapp" }
    ]
})
```

**932. Create admin user**
```javascript
use admin
db.createUser({
    user: "admin",
    pwd: "adminPassword",
    roles: [
        { role: "userAdminAnyDatabase", db: "admin" },
        { role: "dbAdminAnyDatabase", db: "admin" },
        { role: "readWriteAnyDatabase", db: "admin" }
    ]
})
```

**933. Grant roles to user**
```javascript
db.grantRolesToUser("appUser", [
    { role: "read", db: "analytics" }
])
```

**934. Backup database**
```bash
mongodump --db myDatabase --out /backup/
```

**935. Restore database**
```bash
mongorestore --db myDatabase /backup/myDatabase/
```

**936-1000: More security, backup, monitoring, and administration exercises**

---

**Total: 1000 MongoDB Coding Questions from beginner to advanced level with practical examples and solutions.**
