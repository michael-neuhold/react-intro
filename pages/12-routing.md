# Routing 🔀

Rendering different components based on the current path or query

```mermaid
stateDiagram
    direction LR
    [*] --> App: /
    App --> LoginPage: navigate to /login
    App --> Feed: navigate to /feed
    Feed --> FollowingFeed: /feed?filter=following
    App --> NewPost: navigate to /create
```

---
layout: iframe-right
url: https://reactrouter.com/
scale: 0.8
---

# React Router

[reactrouter.com](https://reactrouter.com/)

Add to your project with

`npm i react-router`

<small>
For client side rendered applications we'll use it in <strong>declarative mode</strong> where routes defined as JSX components.
</small>

---

# Routing example

````md magic-move
```jsx
import { BrowserRouter } from "react-router";

<BrowserRouter></BrowserRouter>;
```

```jsx
...
import { BrowserRouter, Routes, Route } from "react-router";

<BrowserRouter>
  <Routes>
    <Route index element={<Home />} />
    <Route path="about" element={<About />} />
  </Routes>
</BrowserRouter>
```

```jsx
...
import { BrowserRouter, Routes, Route } from "react-router";

<BrowserRouter>
  <Routes>
    <Route index element={<Home />} />
    <Route path="about" element={<About />} />

    {/* layout route */}
    <Route element={<AuthLayout />}>
      <Route path="login" element={<Login />} />
      <Route path="register" element={<Register />} />
    </Route>
  </Routes>
</BrowserRouter>
```

```jsx
...
import { BrowserRouter, Routes, Route } from "react-router";

<BrowserRouter>
  <Routes>
    <Route index element={<Home />} />
    <Route path="about" element={<About />} />

    {/* layout route */}
    <Route element={<AuthLayout />}>
      <Route path="login" element={<Login />} />
      <Route path="register" element={<Register />} />
    </Route>

    {/* nested routes */}
    <Route path="concerts">
      <Route index element={<ConcertsHome />} />
      <Route path=":city" element={<City />} />
      <Route path="trending" element={<Trending />} />
    </Route>
  </Routes>
</BrowserRouter>
```
````

<small abs-br m-6>see also [reactrouter.com/start/library/routing](https://reactrouter.com/start/library/routing)</small>
<small abs-tr p-5 opacity-70><logos-angular-icon/> ← `provideRouter`</small>

---

# Switching routes within the app

Replace `anchor` tags with `Link`

````md magic-move
```jsx
<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/login">Login</a>
  <a href="/register">Register</a>
  <a href="/concerts">Concerts</a>
</nav>
```

```jsx
<nav>
  <Link to="/">Home</Link>
  <Link to="/about">About</Link>
  <Link to="/login">Login</Link>
  <Link to="/register">Register</Link>
  <Link to="/concerts">Concerts</Link>
</nav>
```
````

---

# Accessing path and query variables

Given we are within the route /posts/:postId

```jsx
import { useParams } from "react-router";

export const PostDetails = () => {
  const params = useParams();

  const postId = params.postId; // <- contains the path parameter

...
};

```

For query params a similar hook can be used:

```jsx
import { useSearchParams } from "react-router";
...
const [searchParams, setSearchParams] = useSearchParams();
...
```

---

# Where to go next 🧭

Remember SSR / CSR / SSG from the beginning? React can do all of them, with a framework

<v-clicks text-lg>

- **React Router** in framework mode <logos-react-router p-0.2/> <small>← routing + data loading + SSR</small>
- **Next.js** <logos-nextjs-icon p-0.2/> <small>← React Server Components, SSR, SSG</small>
- **TanStack Start** <simple-icons-tanstack p-0.2/> <small>← type-safe routing + SSR</small>
- **React Compiler** <small>← automatic memoization, no more `useMemo` / `useCallback`</small>

</v-clicks>

<div v-click mt-10>

📚 Best place to continue: [react.dev/learn](https://react.dev/learn)

</div>
