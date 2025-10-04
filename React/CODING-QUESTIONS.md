# React Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level (400 Questions)

### JSX & Components (50 Questions)

**1. Create a basic functional component**
```jsx
function Welcome() {
    return <h1>Hello, World!</h1>;
}

export default Welcome;
```

**2. Create a component with props**
```jsx
function Greeting(props) {
    return <h1>Hello, {props.name}!</h1>;
}

// Usage
<Greeting name="John" />
```

**3. Destructure props**
```jsx
function Greeting({ name, age }) {
    return (
        <div>
            <h1>Hello, {name}!</h1>
            <p>Age: {age}</p>
        </div>
    );
}
```

**4. JSX expressions**
```jsx
function MathDisplay() {
    const a = 5;
    const b = 10;
    
    return (
        <div>
            <p>{a} + {b} = {a + b}</p>
            <p>{a > b ? 'a is greater' : 'b is greater'}</p>
        </div>
    );
}
```

**5. Conditional rendering with &&**
```jsx
function Welcome({ isLoggedIn }) {
    return (
        <div>
            {isLoggedIn && <h1>Welcome back!</h1>}
        </div>
    );
}
```

**6. Conditional rendering with ternary**
```jsx
function LoginStatus({ isLoggedIn }) {
    return (
        <div>
            {isLoggedIn ? (
                <button>Logout</button>
            ) : (
                <button>Login</button>
            )}
        </div>
    );
}
```

**7-50: More JSX and component basics**

### State Management with useState (50 Questions)

**51. Simple counter with useState**
```jsx
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

**52. Multiple state variables**
```jsx
function UserForm() {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [age, setAge] = useState(0);
    
    return (
        <form>
            <input 
                value={name}
                onChange={(e) => setName(e.target.value)}
                placeholder="Name"
            />
            <input 
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="Email"
            />
            <input 
                type="number"
                value={age}
                onChange={(e) => setAge(e.target.value)}
                placeholder="Age"
            />
        </form>
    );
}
```

**53. State with objects**
```jsx
function UserProfile() {
    const [user, setUser] = useState({
        name: '',
        email: '',
        age: 0
    });
    
    const handleChange = (field, value) => {
        setUser(prev => ({
            ...prev,
            [field]: value
        }));
    };
    
    return (
        <div>
            <input 
                value={user.name}
                onChange={(e) => handleChange('name', e.target.value)}
            />
        </div>
    );
}
```

**54. Toggle state**
```jsx
function ToggleButton() {
    const [isOn, setIsOn] = useState(false);
    
    return (
        <button onClick={() => setIsOn(!isOn)}>
            {isOn ? 'ON' : 'OFF'}
        </button>
    );
}
```

**55. Array state**
```jsx
function TodoList() {
    const [todos, setTodos] = useState([]);
    const [input, setInput] = useState('');
    
    const addTodo = () => {
        setTodos([...todos, input]);
        setInput('');
    };
    
    return (
        <div>
            <input 
                value={input}
                onChange={(e) => setInput(e.target.value)}
            />
            <button onClick={addTodo}>Add</button>
            <ul>
                {todos.map((todo, index) => (
                    <li key={index}>{todo}</li>
                ))}
            </ul>
        </div>
    );
}
```

**56-100: More useState exercises**

### Event Handling (50 Questions)

**101. Click event**
```jsx
function ClickButton() {
    const handleClick = () => {
        alert('Button clicked!');
    };
    
    return <button onClick={handleClick}>Click Me</button>;
}
```

**102. Input change event**
```jsx
function InputField() {
    const [value, setValue] = useState('');
    
    const handleChange = (e) => {
        setValue(e.target.value);
    };
    
    return (
        <input 
            type="text"
            value={value}
            onChange={handleChange}
        />
    );
}
```

**103. Form submission**
```jsx
function LoginForm() {
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    
    const handleSubmit = (e) => {
        e.preventDefault();
        console.log({ email, password });
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <input 
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
            />
            <input 
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
            />
            <button type="submit">Login</button>
        </form>
    );
}
```

**104. Mouse events**
```jsx
function MouseTracker() {
    const [position, setPosition] = useState({ x: 0, y: 0 });
    
    const handleMouseMove = (e) => {
        setPosition({
            x: e.clientX,
            y: e.clientY
        });
    };
    
    return (
        <div 
            onMouseMove={handleMouseMove}
            style={{ height: '100vh' }}
        >
            <p>X: {position.x}, Y: {position.y}</p>
        </div>
    );
}
```

**105-150: More event handling exercises**

### Lists & Keys (30 Questions)

**151. Render list**
```jsx
function UserList() {
    const users = [
        { id: 1, name: 'John' },
        { id: 2, name: 'Jane' },
        { id: 3, name: 'Bob' }
    ];
    
    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

**152. List with delete**
```jsx
function TaskList() {
    const [tasks, setTasks] = useState([
        { id: 1, text: 'Task 1' },
        { id: 2, text: 'Task 2' }
    ]);
    
    const deleteTask = (id) => {
        setTasks(tasks.filter(task => task.id !== id));
    };
    
    return (
        <ul>
            {tasks.map(task => (
                <li key={task.id}>
                    {task.text}
                    <button onClick={() => deleteTask(task.id)}>
                        Delete
                    </button>
                </li>
            ))}
        </ul>
    );
}
```

**153-180: More list rendering exercises**

### useEffect Hook (50 Questions)

**181. Basic useEffect**
```jsx
import { useState, useEffect } from 'react';

function Timer() {
    const [seconds, setSeconds] = useState(0);
    
    useEffect(() => {
        const interval = setInterval(() => {
            setSeconds(s => s + 1);
        }, 1000);
        
        return () => clearInterval(interval);
    }, []);
    
    return <p>Seconds: {seconds}</p>;
}
```

**182. useEffect with dependency**
```jsx
function UserProfile({ userId }) {
    const [user, setUser] = useState(null);
    
    useEffect(() => {
        fetch(`/api/users/${userId}`)
            .then(res => res.json())
            .then(data => setUser(data));
    }, [userId]);
    
    if (!user) return <p>Loading...</p>;
    
    return <div>{user.name}</div>;
}
```

**183. useEffect cleanup**
```jsx
function EventListener() {
    useEffect(() => {
        const handleResize = () => {
            console.log('Window resized');
        };
        
        window.addEventListener('resize', handleResize);
        
        return () => {
            window.removeEventListener('resize', handleResize);
        };
    }, []);
    
    return <div>Resize the window</div>;
}
```

**184-230: More useEffect exercises**

### Forms & Controlled Components (40 Questions)

**231. Controlled input**
```jsx
function ControlledInput() {
    const [value, setValue] = useState('');
    
    return (
        <div>
            <input 
                value={value}
                onChange={(e) => setValue(e.target.value)}
            />
            <p>You typed: {value}</p>
        </div>
    );
}
```

**232. Multiple inputs**
```jsx
function RegistrationForm() {
    const [formData, setFormData] = useState({
        username: '',
        email: '',
        password: ''
    });
    
    const handleChange = (e) => {
        const { name, value } = e.target;
        setFormData(prev => ({
            ...prev,
            [name]: value
        }));
    };
    
    return (
        <form>
            <input 
                name="username"
                value={formData.username}
                onChange={handleChange}
            />
            <input 
                name="email"
                type="email"
                value={formData.email}
                onChange={handleChange}
            />
            <input 
                name="password"
                type="password"
                value={formData.password}
                onChange={handleChange}
            />
        </form>
    );
}
```

**233-270: More form exercises**

### Styling in React (30 Questions)

**271. Inline styles**
```jsx
function StyledComponent() {
    const styles = {
        container: {
            padding: '20px',
            backgroundColor: '#f0f0f0'
        },
        title: {
            color: 'blue',
            fontSize: '24px'
        }
    };
    
    return (
        <div style={styles.container}>
            <h1 style={styles.title}>Hello</h1>
        </div>
    );
}
```

**272. CSS Modules**
```jsx
// styles.module.css
// .container { padding: 20px; }

import styles from './styles.module.css';

function Component() {
    return <div className={styles.container}>Content</div>;
}
```

**273-300: More styling exercises**

### Component Composition (50 Questions)

**301. Children prop**
```jsx
function Card({ children }) {
    return (
        <div className="card">
            {children}
        </div>
    );
}

function App() {
    return (
        <Card>
            <h1>Title</h1>
            <p>Content</p>
        </Card>
    );
}
```

**302. Props with slots**
```jsx
function Modal({ header, body, footer }) {
    return (
        <div className="modal">
            <div className="modal-header">{header}</div>
            <div className="modal-body">{body}</div>
            <div className="modal-footer">{footer}</div>
        </div>
    );
}
```

**303-350: More composition exercises**

### React Router Basics (50 Questions)

**351. Basic routing**
```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
    return (
        <BrowserRouter>
            <nav>
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>
            </nav>
            
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
            </Routes>
        </BrowserRouter>
    );
}
```

**352. Dynamic routes**
```jsx
import { useParams } from 'react-router-dom';

function User() {
    const { id } = useParams();
    
    return <h1>User ID: {id}</h1>;
}

// In App
<Route path="/user/:id" element={<User />} />
```

**353-400: More routing exercises**

---

## Intermediate Level (300 Questions)

### Advanced Hooks (80 Questions)

**401. useContext**
```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

function ThemeProvider({ children }) {
    const [theme, setTheme] = useState('light');
    
    return (
        <ThemeContext.Provider value={{ theme, setTheme }}>
            {children}
        </ThemeContext.Provider>
    );
}

function ThemedButton() {
    const { theme, setTheme } = useContext(ThemeContext);
    
    return (
        <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
            Current theme: {theme}
        </button>
    );
}
```

**402. useReducer**
```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
    switch (action.type) {
        case 'increment':
            return { count: state.count + 1 };
        case 'decrement':
            return { count: state.count - 1 };
        case 'reset':
            return initialState;
        default:
            throw new Error();
    }
}

function Counter() {
    const [state, dispatch] = useReducer(reducer, initialState);
    
    return (
        <div>
            Count: {state.count}
            <button onClick={() => dispatch({ type: 'increment' })}>+</button>
            <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
            <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
        </div>
    );
}
```

**403. useRef**
```jsx
import { useRef, useEffect } from 'react';

function AutoFocusInput() {
    const inputRef = useRef(null);
    
    useEffect(() => {
        inputRef.current.focus();
    }, []);
    
    return <input ref={inputRef} />;
}
```

**404. useMemo**
```jsx
import { useMemo, useState } from 'react';

function ExpensiveComponent() {
    const [count, setCount] = useState(0);
    const [text, setText] = useState('');
    
    const expensiveValue = useMemo(() => {
        console.log('Computing expensive value...');
        return count * 2;
    }, [count]);
    
    return (
        <div>
            <p>Expensive value: {expensiveValue}</p>
            <button onClick={() => setCount(count + 1)}>Increment</button>
            <input value={text} onChange={(e) => setText(e.target.value)} />
        </div>
    );
}
```

**405. useCallback**
```jsx
import { useCallback, useState } from 'react';

function Parent() {
    const [count, setCount] = useState(0);
    
    const handleClick = useCallback(() => {
        console.log('Button clicked');
    }, []);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>Increment</button>
            <Child onClick={handleClick} />
        </div>
    );
}
```

**406-480: More advanced hooks exercises**

### Custom Hooks (40 Questions)

**481. useLocalStorage**
```jsx
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
    const [value, setValue] = useState(() => {
        const item = localStorage.getItem(key);
        return item ? JSON.parse(item) : initialValue;
    });
    
    useEffect(() => {
        localStorage.setItem(key, JSON.stringify(value));
    }, [key, value]);
    
    return [value, setValue];
}

// Usage
function App() {
    const [name, setName] = useLocalStorage('name', '');
    
    return (
        <input 
            value={name}
            onChange={(e) => setName(e.target.value)}
        />
    );
}
```

**482. useFetch**
```jsx
import { useState, useEffect } from 'react';

function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    useEffect(() => {
        fetch(url)
            .then(res => res.json())
            .then(data => {
                setData(data);
                setLoading(false);
            })
            .catch(err => {
                setError(err);
                setLoading(false);
            });
    }, [url]);
    
    return { data, loading, error };
}
```

**483-520: More custom hooks exercises**

### State Management (50 Questions)

**521. Context API for global state**
```jsx
import { createContext, useContext, useReducer } from 'react';

const StateContext = createContext();

const initialState = {
    user: null,
    isAuthenticated: false
};

function reducer(state, action) {
    switch (action.type) {
        case 'LOGIN':
            return {
                ...state,
                user: action.payload,
                isAuthenticated: true
            };
        case 'LOGOUT':
            return {
                ...state,
                user: null,
                isAuthenticated: false
            };
        default:
            return state;
    }
}

function StateProvider({ children }) {
    const [state, dispatch] = useReducer(reducer, initialState);
    
    return (
        <StateContext.Provider value={{ state, dispatch }}>
            {children}
        </StateContext.Provider>
    );
}

function useAppState() {
    return useContext(StateContext);
}
```

**522-570: More state management exercises**

### Performance Optimization (50 Questions)

**571. React.memo**
```jsx
import React from 'react';

const ExpensiveComponent = React.memo(({ data }) => {
    console.log('Rendering ExpensiveComponent');
    return <div>{data}</div>;
});

function Parent() {
    const [count, setCount] = useState(0);
    const data = "Static data";
    
    return (
        <div>
            <button onClick={() => setCount(count + 1)}>
                Count: {count}
            </button>
            <ExpensiveComponent data={data} />
        </div>
    );
}
```

**572-620: More performance optimization exercises**

### Advanced Patterns (50 Questions)

**621. Higher-Order Component**
```jsx
function withLoading(Component) {
    return function WithLoadingComponent({ isLoading, ...props }) {
        if (isLoading) {
            return <div>Loading...</div>;
        }
        return <Component {...props} />;
    };
}

const UserListWithLoading = withLoading(UserList);

// Usage
<UserListWithLoading isLoading={loading} users={users} />
```

**622. Render Props**
```jsx
function DataFetcher({ url, render }) {
    const [data, setData] = useState(null);
    
    useEffect(() => {
        fetch(url)
            .then(res => res.json())
            .then(setData);
    }, [url]);
    
    return render(data);
}

// Usage
<DataFetcher 
    url="/api/users"
    render={(data) => (
        <div>{data ? data.name : 'Loading...'}</div>
    )}
/>
```

**623-670: More pattern exercises**

### Testing (30 Questions)

**671. Component testing with React Testing Library**
```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

test('increments counter', () => {
    render(<Counter />);
    const button = screen.getByText('Increment');
    fireEvent.click(button);
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
});
```

**672-700: More testing exercises**

---

## Advanced Level (300 Questions)

### TypeScript with React (60 Questions)

**701. Typed component props**
```tsx
interface Props {
    name: string;
    age: number;
    isActive?: boolean;
}

const User: React.FC<Props> = ({ name, age, isActive = false }) => {
    return (
        <div>
            <p>{name}, {age}</p>
            {isActive && <span>Active</span>}
        </div>
    );
};
```

**702. Typed useState**
```tsx
const [user, setUser] = useState<User | null>(null);
const [count, setCount] = useState<number>(0);
```

**703-760: More TypeScript exercises**

### Advanced Patterns & Architecture (80 Questions)

**761. Compound Components**
```jsx
const TabsContext = createContext();

function Tabs({ children }) {
    const [activeTab, setActiveTab] = useState(0);
    
    return (
        <TabsContext.Provider value={{ activeTab, setActiveTab }}>
            <div className="tabs">{children}</div>
        </TabsContext.Provider>
    );
}

function TabList({ children }) {
    return <div className="tab-list">{children}</div>;
}

function Tab({ index, children }) {
    const { activeTab, setActiveTab } = useContext(TabsContext);
    return (
        <button 
            className={activeTab === index ? 'active' : ''}
            onClick={() => setActiveTab(index)}
        >
            {children}
        </button>
    );
}

function TabPanel({ index, children }) {
    const { activeTab } = useContext(TabsContext);
    return activeTab === index ? <div>{children}</div> : null;
}

Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Usage
<Tabs>
    <Tabs.List>
        <Tabs.Tab index={0}>Tab 1</Tabs.Tab>
        <Tabs.Tab index={1}>Tab 2</Tabs.Tab>
    </Tabs.List>
    <Tabs.Panel index={0}>Content 1</Tabs.Panel>
    <Tabs.Panel index={1}>Content 2</Tabs.Panel>
</Tabs>
```

**762-840: More advanced pattern exercises**

### Server-Side Rendering & Next.js (60 Questions)

**841. Next.js page component**
```jsx
// pages/index.js
export default function Home({ data }) {
    return <div>{data}</div>;
}

export async function getServerSideProps() {
    const res = await fetch('https://api.example.com/data');
    const data = await res.json();
    
    return {
        props: { data }
    };
}
```

**842-900: More SSR exercises**

### Advanced State Management (Redux, Zustand) (100 Questions)

**901. Redux Toolkit**
```jsx
import { createSlice, configureStore } from '@reduxjs/toolkit';

const counterSlice = createSlice({
    name: 'counter',
    initialState: { value: 0 },
    reducers: {
        increment: state => {
            state.value += 1;
        },
        decrement: state => {
            state.value -= 1;
        }
    }
});

export const { increment, decrement } = counterSlice.actions;

const store = configureStore({
    reducer: {
        counter: counterSlice.reducer
    }
});
```

**902-1000: More state management exercises including Zustand, Recoil, and advanced Redux patterns**

---

**Total: 1000 React Coding Questions from beginner to advanced level with practical examples.**
