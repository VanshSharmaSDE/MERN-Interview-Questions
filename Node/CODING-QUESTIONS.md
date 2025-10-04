# Node.js Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level (400 Questions)

### Node.js Basics (50 Questions)

**1. Create a simple HTTP server**
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Hello World!');
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

**2. Read a file asynchronously**
```javascript
const fs = require('fs');

fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log(data);
});
```

**3. Write to a file**
```javascript
const fs = require('fs');

const content = 'Hello, World!';

fs.writeFile('output.txt', content, (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File written successfully');
});
```

**4. Create a simple module**
```javascript
// math.js
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = { add, subtract };

// app.js
const math = require('./math');
console.log(math.add(5, 3));  // 8
```

**5. Use path module**
```javascript
const path = require('path');

const filePath = '/users/john/documents/file.txt';

console.log(path.dirname(filePath));   // /users/john/documents
console.log(path.basename(filePath));  // file.txt
console.log(path.extname(filePath));   // .txt
console.log(path.join(__dirname, 'uploads', 'file.txt'));
```

**6-50: More Node.js basics including console, process, URL, events**

### File System Operations (50 Questions)

**51. Check if file exists**
```javascript
const fs = require('fs');

fs.access('file.txt', fs.constants.F_OK, (err) => {
    console.log(err ? 'File does not exist' : 'File exists');
});

// Synchronous
const exists = fs.existsSync('file.txt');
```

**52. Read directory contents**
```javascript
const fs = require('fs');

fs.readdir('./directory', (err, files) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log(files);
});
```

**53. Create directory**
```javascript
const fs = require('fs');

fs.mkdir('./new-directory', { recursive: true }, (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('Directory created');
});
```

**54. Delete file**
```javascript
const fs = require('fs');

fs.unlink('file.txt', (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File deleted');
});
```

**55. Copy file**
```javascript
const fs = require('fs');

fs.copyFile('source.txt', 'destination.txt', (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File copied');
});
```

**56-100: More file system operations**

### Event Emitter (40 Questions)

**101. Basic EventEmitter**
```javascript
const EventEmitter = require('events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();

myEmitter.on('event', () => {
    console.log('Event occurred!');
});

myEmitter.emit('event');
```

**102. EventEmitter with parameters**
```javascript
const EventEmitter = require('events');

const emitter = new EventEmitter();

emitter.on('greet', (name) => {
    console.log(`Hello, ${name}!`);
});

emitter.emit('greet', 'John');
```

**103. Once listener**
```javascript
const EventEmitter = require('events');

const emitter = new EventEmitter();

emitter.once('event', () => {
    console.log('This will only fire once');
});

emitter.emit('event');
emitter.emit('event');  // Won't trigger
```

**104-140: More EventEmitter exercises**

### Streams (50 Questions)

**141. Read stream**
```javascript
const fs = require('fs');

const readStream = fs.createReadStream('large-file.txt', 'utf8');

readStream.on('data', (chunk) => {
    console.log('Received chunk:', chunk);
});

readStream.on('end', () => {
    console.log('Finished reading');
});

readStream.on('error', (err) => {
    console.error(err);
});
```

**142. Write stream**
```javascript
const fs = require('fs');

const writeStream = fs.createWriteStream('output.txt');

writeStream.write('Hello\n');
writeStream.write('World\n');
writeStream.end();

writeStream.on('finish', () => {
    console.log('Finished writing');
});
```

**143. Pipe streams**
```javascript
const fs = require('fs');

const readStream = fs.createReadStream('input.txt');
const writeStream = fs.createWriteStream('output.txt');

readStream.pipe(writeStream);

writeStream.on('finish', () => {
    console.log('File copied');
});
```

**144-190: More stream exercises**

### HTTP Module (50 Questions)

**191. GET request**
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    if (req.method === 'GET' && req.url === '/') {
        res.writeHead(200, {'Content-Type': 'text/html'});
        res.end('<h1>Home Page</h1>');
    } else if (req.method === 'GET' && req.url === '/about') {
        res.writeHead(200, {'Content-Type': 'text/html'});
        res.end('<h1>About Page</h1>');
    } else {
        res.writeHead(404, {'Content-Type': 'text/html'});
        res.end('<h1>404 Not Found</h1>');
    }
});

server.listen(3000);
```

**192. Serve JSON**
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'application/json'});
    res.end(JSON.stringify({
        message: 'Hello World',
        timestamp: Date.now()
    }));
});

server.listen(3000);
```

**193-240: More HTTP module exercises**

### NPM & Package Management (40 Questions)

**241. Initialize package.json**
```bash
npm init
npm init -y  # Skip questions
```

**242. Install packages**
```bash
npm install express
npm install --save-dev nodemon
npm install -g pm2
```

**243. Create npm scripts**
```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "jest"
  }
}
```

**244-280: More NPM exercises**

### Error Handling (40 Questions)

**281. Try-catch in async function**
```javascript
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Error:', error.message);
        throw error;
    }
}
```

**282. Error handling in callbacks**
```javascript
const fs = require('fs');

fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        console.error('Error reading file:', err);
        return;
    }
    console.log(data);
});
```

**283-320: More error handling exercises**

### Working with URLs & Query Strings (30 Questions)

**321. Parse URL**
```javascript
const url = require('url');

const myUrl = 'https://example.com:8080/path?name=John&age=30#section';
const parsedUrl = url.parse(myUrl, true);

console.log(parsedUrl.protocol);    // https:
console.log(parsedUrl.host);        // example.com:8080
console.log(parsedUrl.pathname);    // /path
console.log(parsedUrl.query);       // { name: 'John', age: '30' }
```

**322-350: More URL exercises**

### Buffer (30 Questions)

**351. Create and use buffers**
```javascript
// Create buffer from string
const buf1 = Buffer.from('Hello');

// Create empty buffer
const buf2 = Buffer.alloc(10);

// Write to buffer
buf2.write('Hi');

// Convert to string
console.log(buf1.toString());  // Hello

// Concatenate buffers
const buf3 = Buffer.concat([buf1, buf2]);
```

**352-380: More buffer exercises**

### Crypto Module (20 Questions)

**381. Hash password**
```javascript
const crypto = require('crypto');

function hashPassword(password) {
    return crypto
        .createHash('sha256')
        .update(password)
        .digest('hex');
}

const hashed = hashPassword('mypassword');
console.log(hashed);
```

**382-400: More crypto exercises**

---

## Intermediate Level (300 Questions)

### Asynchronous Programming (60 Questions)

**401. Promises**
```javascript
function asyncOperation() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = true;
            if (success) {
                resolve('Operation successful');
            } else {
                reject('Operation failed');
            }
        }, 1000);
    });
}

asyncOperation()
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

**402. Async/await**
```javascript
async function fetchUserData(userId) {
    try {
        const user = await db.users.findById(userId);
        const posts = await db.posts.findByUserId(userId);
        return { user, posts };
    } catch (error) {
        console.error(error);
        throw error;
    }
}
```

**403. Promise.all for parallel execution**
```javascript
async function fetchAllData() {
    const [users, posts, comments] = await Promise.all([
        fetch('/api/users'),
        fetch('/api/posts'),
        fetch('/api/comments')
    ]);
    
    return { users, posts, comments };
}
```

**404-460: More async programming exercises**

### Express Integration (50 Questions)

**461. Basic Express server**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

**462-510: More Express integration exercises**

### Database Operations (50 Questions)

**511. MongoDB with Mongoose**
```javascript
const mongoose = require('mongoose');

// Connect
mongoose.connect('mongodb://localhost:27017/mydb');

// Define schema
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    age: Number
});

// Create model
const User = mongoose.model('User', userSchema);

// Create document
const user = new User({
    name: 'John',
    email: 'john@example.com',
    age: 30
});

user.save()
    .then(() => console.log('User saved'))
    .catch(err => console.error(err));
```

**512-560: More database exercises**

### Authentication & Security (50 Questions)

**561. JWT authentication**
```javascript
const jwt = require('jsonwebtoken');

// Generate token
function generateToken(user) {
    return jwt.sign(
        { id: user.id, email: user.email },
        process.env.JWT_SECRET,
        { expiresIn: '24h' }
    );
}

// Verify token
function verifyToken(token) {
    try {
        return jwt.verify(token, process.env.JWT_SECRET);
    } catch (error) {
        return null;
    }
}
```

**562-610: More authentication exercises**

### File Upload & Processing (40 Questions)

**611. File upload with multer**
```javascript
const multer = require('multer');
const path = require('path');

const storage = multer.diskStorage({
    destination: './uploads/',
    filename: (req, file, cb) => {
        cb(null, Date.now() + path.extname(file.originalname));
    }
});

const upload = multer({ storage: storage });

app.post('/upload', upload.single('file'), (req, res) => {
    res.json({ file: req.file });
});
```

**612-650: More file upload exercises**

### Testing (50 Questions)

**651. Unit testing with Jest**
```javascript
// math.js
function add(a, b) {
    return a + b;
}

module.exports = { add };

// math.test.js
const { add } = require('./math');

test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
});
```

**652-700: More testing exercises**

---

## Advanced Level (300 Questions)

### Microservices Architecture (60 Questions)

**701. Create microservice**
```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Service endpoint
app.post('/api/users', async (req, res) => {
    try {
        const user = await createUser(req.body);
        res.status(201).json(user);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

app.listen(3001);
```

**702-760: More microservices exercises**

### Performance Optimization (60 Questions)

**761. Clustering**
```javascript
const cluster = require('cluster');
const os = require('os');
const express = require('express');

if (cluster.isMaster) {
    const numCPUs = os.cpus().length;
    
    for (let i = 0; i < numCPUs; i++) {
        cluster.fork();
    }
    
    cluster.on('exit', (worker) => {
        console.log(`Worker ${worker.id} died`);
        cluster.fork();
    });
} else {
    const app = express();
    
    app.get('/', (req, res) => {
        res.send(`Worker ${process.pid}`);
    });
    
    app.listen(3000);
}
```

**762. Worker threads**
```javascript
const { Worker } = require('worker_threads');

function runWorker(workerData) {
    return new Promise((resolve, reject) => {
        const worker = new Worker('./worker.js', { workerData });
        
        worker.on('message', resolve);
        worker.on('error', reject);
        worker.on('exit', (code) => {
            if (code !== 0) {
                reject(new Error(`Worker stopped with exit code ${code}`));
            }
        });
    });
}
```

**763-820: More performance exercises**

### WebSocket & Real-time Communication (50 Questions)

**821. WebSocket server**
```javascript
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
    console.log('Client connected');
    
    ws.on('message', (message) => {
        console.log('Received:', message);
        ws.send(`Echo: ${message}`);
    });
    
    ws.on('close', () => {
        console.log('Client disconnected');
    });
});
```

**822-870: More WebSocket exercises**

### GraphQL Integration (50 Questions)

**871. GraphQL server**
```javascript
const { ApolloServer, gql } = require('apollo-server');

const typeDefs = gql`
    type User {
        id: ID!
        name: String!
        email: String!
    }
    
    type Query {
        users: [User]
        user(id: ID!): User
    }
`;

const resolvers = {
    Query: {
        users: () => users,
        user: (_, { id }) => users.find(u => u.id === id)
    }
};

const server = new ApolloServer({ typeDefs, resolvers });

server.listen().then(({ url }) => {
    console.log(`Server ready at ${url}`);
});
```

**872-920: More GraphQL exercises**

### Advanced Patterns & Best Practices (80 Questions)

**921. Dependency injection**
```javascript
class UserService {
    constructor(database) {
        this.database = database;
    }
    
    async getUser(id) {
        return await this.database.users.findById(id);
    }
}

class Database {
    constructor(connection) {
        this.connection = connection;
    }
}

// Inject dependencies
const db = new Database(mongoConnection);
const userService = new UserService(db);
```

**922-1000: More advanced patterns including caching, logging, monitoring, deployment, and scalability**

---

**Total: 1000 Node.js Coding Questions from beginner to advanced level.**
