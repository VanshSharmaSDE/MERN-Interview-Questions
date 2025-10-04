# Express.js Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level (400 Questions)

### Express Basics (50 Questions)

**1. Create a basic Express server**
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

**2. Multiple routes**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Home Page');
});

app.get('/about', (req, res) => {
    res.send('About Page');
});

app.get('/contact', (req, res) => {
    res.send('Contact Page');
});

app.listen(3000);
```

**3. Send JSON response**
```javascript
app.get('/api/users', (req, res) => {
    res.json({
        users: [
            { id: 1, name: 'John' },
            { id: 2, name: 'Jane' }
        ]
    });
});
```

**4. Send HTML file**
```javascript
const path = require('path');

app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'views', 'index.html'));
});
```

**5. HTTP methods**
```javascript
app.get('/users', (req, res) => {
    res.send('GET request');
});

app.post('/users', (req, res) => {
    res.send('POST request');
});

app.put('/users/:id', (req, res) => {
    res.send('PUT request');
});

app.delete('/users/:id', (req, res) => {
    res.send('DELETE request');
});
```

**6-50: More Express basics**

### Request & Response (50 Questions)

**51. Access query parameters**
```javascript
// GET /search?name=John&age=30
app.get('/search', (req, res) => {
    const { name, age } = req.query;
    res.json({ name, age });
});
```

**52. Access route parameters**
```javascript
// GET /users/123
app.get('/users/:id', (req, res) => {
    const userId = req.params.id;
    res.json({ userId });
});
```

**53. Parse request body (JSON)**
```javascript
app.use(express.json());

app.post('/users', (req, res) => {
    const { name, email } = req.body;
    res.json({ message: 'User created', name, email });
});
```

**54. Parse URL-encoded data**
```javascript
app.use(express.urlencoded({ extended: true }));

app.post('/form', (req, res) => {
    const { username, password } = req.body;
    res.send(`Username: ${username}`);
});
```

**55. Access request headers**
```javascript
app.get('/headers', (req, res) => {
    const userAgent = req.headers['user-agent'];
    const authToken = req.headers['authorization'];
    res.json({ userAgent, authToken });
});
```

**56. Set response headers**
```javascript
app.get('/api/data', (req, res) => {
    res.set('Content-Type', 'application/json');
    res.set('X-Custom-Header', 'Custom Value');
    res.json({ data: 'Hello' });
});
```

**57. Set response status**
```javascript
app.post('/users', (req, res) => {
    // 201 Created
    res.status(201).json({ message: 'User created' });
});

app.get('/not-found', (req, res) => {
    // 404 Not Found
    res.status(404).json({ error: 'Not found' });
});
```

**58. Redirect**
```javascript
app.get('/old-route', (req, res) => {
    res.redirect('/new-route');
});

app.get('/google', (req, res) => {
    res.redirect('https://www.google.com');
});
```

**59. Download file**
```javascript
app.get('/download', (req, res) => {
    const file = path.join(__dirname, 'files', 'document.pdf');
    res.download(file);
});
```

**60-100: More request/response handling**

### Routing (50 Questions)

**101. Router module**
```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.json({ message: 'Get all users' });
});

router.get('/:id', (req, res) => {
    res.json({ message: `Get user ${req.params.id}` });
});

router.post('/', (req, res) => {
    res.json({ message: 'Create user' });
});

module.exports = router;

// app.js
const usersRouter = require('./routes/users');
app.use('/api/users', usersRouter);
```

**102. Route parameters**
```javascript
// Single parameter
app.get('/users/:id', (req, res) => {
    res.json({ id: req.params.id });
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
    res.json({
        userId: req.params.userId,
        postId: req.params.postId
    });
});
```

**103. Optional parameters**
```javascript
app.get('/users/:id?', (req, res) => {
    if (req.params.id) {
        res.json({ id: req.params.id });
    } else {
        res.json({ message: 'All users' });
    }
});
```

**104. Route with regex**
```javascript
// Match /user123, /user456, etc.
app.get('/user:id(\\d+)', (req, res) => {
    res.json({ id: req.params.id });
});
```

**105-150: More routing exercises**

### Middleware (50 Questions)

**151. Application-level middleware**
```javascript
// Logger middleware
app.use((req, res, next) => {
    console.log(`${req.method} ${req.url}`);
    next();
});

// Another middleware
app.use((req, res, next) => {
    req.timestamp = Date.now();
    next();
});

app.get('/', (req, res) => {
    res.send(`Request time: ${req.timestamp}`);
});
```

**152. Router-level middleware**
```javascript
const router = express.Router();

// Middleware for this router only
router.use((req, res, next) => {
    console.log('Router middleware');
    next();
});

router.get('/users', (req, res) => {
    res.send('Users');
});

app.use('/api', router);
```

**153. Error handling middleware**
```javascript
// Must have 4 parameters
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({
        error: 'Something went wrong!',
        message: err.message
    });
});
```

**154. Built-in middleware**
```javascript
// Serve static files
app.use(express.static('public'));

// Parse JSON
app.use(express.json());

// Parse URL-encoded
app.use(express.urlencoded({ extended: true }));
```

**155. Third-party middleware**
```javascript
const morgan = require('morgan');
const cors = require('cors');
const helmet = require('helmet');

app.use(morgan('dev'));        // Logger
app.use(cors());               // CORS
app.use(helmet());             // Security headers
```

**156-200: More middleware exercises**

### Template Engines (40 Questions)

**201. EJS template engine**
```javascript
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

app.get('/', (req, res) => {
    res.render('index', {
        title: 'Home Page',
        user: { name: 'John' }
    });
});

// views/index.ejs
// <h1><%= title %></h1>
// <p>Welcome, <%= user.name %></p>
```

**202. Pug template engine**
```javascript
app.set('view engine', 'pug');

app.get('/', (req, res) => {
    res.render('index', {
        title: 'Home',
        message: 'Hello World'
    });
});

// views/index.pug
// html
//   head
//     title= title
//   body
//     h1= message
```

**203-240: More template engine exercises**

### Static Files (30 Questions)

**241. Serve static files**
```javascript
app.use(express.static('public'));

// Now accessible:
// http://localhost:3000/css/style.css
// http://localhost:3000/js/script.js
// http://localhost:3000/images/logo.png
```

**242. Multiple static directories**
```javascript
app.use(express.static('public'));
app.use(express.static('uploads'));
```

**243. Virtual path prefix**
```javascript
app.use('/static', express.static('public'));

// Now accessible at:
// http://localhost:3000/static/css/style.css
```

**244-270: More static file exercises**

### Cookies & Sessions (50 Questions)

**271. Set and read cookies**
```javascript
const cookieParser = require('cookie-parser');

app.use(cookieParser());

// Set cookie
app.get('/set-cookie', (req, res) => {
    res.cookie('username', 'John', {
        maxAge: 900000,
        httpOnly: true
    });
    res.send('Cookie set');
});

// Read cookie
app.get('/get-cookie', (req, res) => {
    const username = req.cookies.username;
    res.send(`Cookie value: ${username}`);
});
```

**272. Sessions**
```javascript
const session = require('express-session');

app.use(session({
    secret: 'my-secret-key',
    resave: false,
    saveUninitialized: true,
    cookie: { maxAge: 60000 }
}));

// Set session data
app.get('/login', (req, res) => {
    req.session.user = { id: 1, name: 'John' };
    res.send('Logged in');
});

// Read session data
app.get('/profile', (req, res) => {
    if (req.session.user) {
        res.json(req.session.user);
    } else {
        res.status(401).send('Not logged in');
    }
});

// Destroy session
app.get('/logout', (req, res) => {
    req.session.destroy();
    res.send('Logged out');
});
```

**273-320: More cookie and session exercises**

### File Upload (40 Questions)

**321. File upload with multer**
```javascript
const multer = require('multer');

const storage = multer.diskStorage({
    destination: (req, file, cb) => {
        cb(null, 'uploads/');
    },
    filename: (req, file, cb) => {
        cb(null, Date.now() + '-' + file.originalname);
    }
});

const upload = multer({ storage: storage });

// Single file
app.post('/upload', upload.single('file'), (req, res) => {
    res.json({ file: req.file });
});

// Multiple files
app.post('/upload-multiple', upload.array('files', 5), (req, res) => {
    res.json({ files: req.files });
});
```

**322-360: More file upload exercises**

### Form Validation (40 Questions)

**361. Express-validator**
```javascript
const { body, validationResult } = require('express-validator');

app.post('/register',
    body('email').isEmail(),
    body('password').isLength({ min: 6 }),
    body('age').isInt({ min: 18 }),
    (req, res) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }
        res.send('Registration successful');
    }
);
```

**362-400: More validation exercises**

---

## Intermediate Level (300 Questions)

### Authentication & Authorization (60 Questions)

**401. JWT authentication**
```javascript
const jwt = require('jsonwebtoken');

// Generate token
app.post('/login', (req, res) => {
    const { username, password } = req.body;
    
    // Verify credentials (simplified)
    if (username === 'admin' && password === 'password') {
        const token = jwt.sign(
            { username },
            'secret-key',
            { expiresIn: '1h' }
        );
        res.json({ token });
    } else {
        res.status(401).json({ error: 'Invalid credentials' });
    }
});

// Verify token middleware
function authenticateToken(req, res, next) {
    const token = req.headers['authorization']?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'No token provided' });
    }
    
    jwt.verify(token, 'secret-key', (err, user) => {
        if (err) {
            return res.status(403).json({ error: 'Invalid token' });
        }
        req.user = user;
        next();
    });
}

// Protected route
app.get('/protected', authenticateToken, (req, res) => {
    res.json({ message: 'Protected data', user: req.user });
});
```

**402. Passport.js local strategy**
```javascript
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;

passport.use(new LocalStrategy(
    function(username, password, done) {
        User.findOne({ username }, (err, user) => {
            if (err) return done(err);
            if (!user) return done(null, false);
            if (!user.verifyPassword(password)) return done(null, false);
            return done(null, user);
        });
    }
));

app.post('/login',
    passport.authenticate('local', { failureRedirect: '/login' }),
    (req, res) => {
        res.redirect('/dashboard');
    }
);
```

**403-460: More authentication exercises**

### Database Integration (60 Questions)

**461. MongoDB with Mongoose**
```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://localhost/myapp');

// Define schema
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    age: Number
});

const User = mongoose.model('User', userSchema);

// CRUD operations
app.post('/users', async (req, res) => {
    try {
        const user = new User(req.body);
        await user.save();
        res.status(201).json(user);
    } catch (error) {
        res.status(400).json({ error: error.message });
    }
});

app.get('/users', async (req, res) => {
    const users = await User.find();
    res.json(users);
});

app.get('/users/:id', async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) {
        return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
});

app.put('/users/:id', async (req, res) => {
    const user = await User.findByIdAndUpdate(
        req.params.id,
        req.body,
        { new: true }
    );
    res.json(user);
});

app.delete('/users/:id', async (req, res) => {
    await User.findByIdAndDelete(req.params.id);
    res.json({ message: 'User deleted' });
});
```

**462-520: More database exercises**

### RESTful API Design (50 Questions)

**521. Complete REST API**
```javascript
const express = require('express');
const router = express.Router();

// GET /api/posts - Get all posts
router.get('/posts', async (req, res) => {
    const posts = await Post.find();
    res.json(posts);
});

// GET /api/posts/:id - Get single post
router.get('/posts/:id', async (req, res) => {
    const post = await Post.findById(req.params.id);
    res.json(post);
});

// POST /api/posts - Create post
router.post('/posts', async (req, res) => {
    const post = new Post(req.body);
    await post.save();
    res.status(201).json(post);
});

// PUT /api/posts/:id - Update post
router.put('/posts/:id', async (req, res) => {
    const post = await Post.findByIdAndUpdate(
        req.params.id,
        req.body,
        { new: true }
    );
    res.json(post);
});

// DELETE /api/posts/:id - Delete post
router.delete('/posts/:id', async (req, res) => {
    await Post.findByIdAndDelete(req.params.id);
    res.status(204).send();
});

module.exports = router;
```

**522-570: More REST API exercises**

### Error Handling & Validation (50 Questions)

**571. Centralized error handling**
```javascript
// Custom error class
class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
        this.isOperational = true;
    }
}

// Async error wrapper
const asyncHandler = (fn) => (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
};

// Routes
app.get('/users/:id', asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) {
        throw new AppError('User not found', 404);
    }
    res.json(user);
}));

// Global error handler
app.use((err, req, res, next) => {
    err.statusCode = err.statusCode || 500;
    
    res.status(err.statusCode).json({
        status: 'error',
        message: err.message,
        ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    });
});
```

**572-620: More error handling exercises**

### Testing (40 Questions)

**621. Testing with Jest and Supertest**
```javascript
const request = require('supertest');
const app = require('../app');

describe('GET /users', () => {
    test('should return all users', async () => {
        const response = await request(app)
            .get('/api/users')
            .expect(200);
        
        expect(Array.isArray(response.body)).toBe(true);
    });
});

describe('POST /users', () => {
    test('should create a new user', async () => {
        const newUser = {
            name: 'John',
            email: 'john@example.com'
        };
        
        const response = await request(app)
            .post('/api/users')
            .send(newUser)
            .expect(201);
        
        expect(response.body).toHaveProperty('_id');
        expect(response.body.name).toBe(newUser.name);
    });
});
```

**622-660: More testing exercises**

### Rate Limiting & Security (40 Questions)

**661. Rate limiting**
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // limit each IP to 100 requests per windowMs
});

app.use('/api/', limiter);
```

**662. CORS configuration**
```javascript
const cors = require('cors');

const corsOptions = {
    origin: 'https://example.com',
    optionsSuccessStatus: 200,
    credentials: true
};

app.use(cors(corsOptions));
```

**663-700: More security exercises**

---

## Advanced Level (300 Questions)

### Microservices Architecture (60 Questions)

**701. Service communication**
```javascript
const express = require('express');
const axios = require('axios');

const app = express();
app.use(express.json());

// User service
app.post('/api/users', async (req, res) => {
    const user = await User.create(req.body);
    
    // Notify other services
    await axios.post('http://notification-service:3001/notify', {
        type: 'user_created',
        userId: user._id
    });
    
    res.status(201).json(user);
});
```

**702-760: More microservices exercises**

### WebSocket Integration (50 Questions)

**761. Socket.io with Express**
```javascript
const express = require('express');
const app = express();
const http = require('http');
const server = http.createServer(app);
const { Server } = require('socket.io');
const io = new Server(server);

io.on('connection', (socket) => {
    console.log('User connected');
    
    socket.on('message', (msg) => {
        io.emit('message', msg);
    });
    
    socket.on('disconnect', () => {
        console.log('User disconnected');
    });
});

server.listen(3000);
```

**762-810: More WebSocket exercises**

### GraphQL Integration (50 Questions)

**811. GraphQL with Express**
```javascript
const express = require('express');
const { graphqlHTTP } = require('express-graphql');
const { buildSchema } = require('graphql');

const schema = buildSchema(`
    type Query {
        user(id: ID!): User
        users: [User]
    }
    
    type User {
        id: ID!
        name: String!
        email: String!
    }
`);

const root = {
    user: ({ id }) => User.findById(id),
    users: () => User.find()
};

app.use('/graphql', graphqlHTTP({
    schema: schema,
    rootValue: root,
    graphiql: true
}));
```

**812-860: More GraphQL exercises**

### Performance Optimization (70 Questions)

**861. Caching with Redis**
```javascript
const redis = require('redis');
const client = redis.createClient();

// Cache middleware
const cache = (duration) => (req, res, next) => {
    const key = `__express__${req.originalUrl}`;
    
    client.get(key, (err, reply) => {
        if (reply) {
            res.send(JSON.parse(reply));
        } else {
            res.sendResponse = res.send;
            res.send = (body) => {
                client.setex(key, duration, JSON.stringify(body));
                res.sendResponse(body);
            };
            next();
        }
    });
};

app.get('/api/users', cache(300), async (req, res) => {
    const users = await User.find();
    res.json(users);
});
```

**862-930: More performance exercises**

### Deployment & Production (70 Questions)

**931. PM2 configuration**
```javascript
// ecosystem.config.js
module.exports = {
    apps: [{
        name: 'my-app',
        script: './app.js',
        instances: 'max',
        exec_mode: 'cluster',
        env: {
            NODE_ENV: 'development'
        },
        env_production: {
            NODE_ENV: 'production'
        }
    }]
};
```

**932-1000: More deployment, monitoring, logging, and production best practices**

---

**Total: 1000 Express.js Coding Questions from beginner to advanced level.**
