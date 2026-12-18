# useEffect ✨

Is an "escape hatch" from the react world

It allows us to:

- run code **after** the rendering of a component happened
- introduce a **side effect** of rendering

Instead of reacting on user events or state changes

<v-clicks>

`useEffect(setup, dependencies?)`

</v-clicks>
<v-clicks>

* `setup` is a function that describes the side effect
* `setup`'s return value can be another function, usually used to clean up
* `dependencies` is an array that should include all **reactive values** used inside the setup function
* If `dependencies` is `undefined`, `setup` will be executed on **every** render
* If `dependencies` is `[]`, `setup` will only be executed **once** for this component

</v-clicks>

<small abs-tr p-5 opacity-70><logos-angular-icon/> ← `effect()` / `ngOnInit` / `ngOnDestroy`</small>
<small abs-br m-6>see also [useEffect 🪝](https://react.dev/reference/react/useEffect)</small>

---

# useEffect ✨ a simple example

````md magic-move
```jsx
import { useEffect, useState } from "react";

export const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  return (
    <span>You have been seeing this component since {seconds} seconds.</span>
  );
};
```

```jsx
import { useEffect, useState } from "react";

export const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prevSeconds => prevSeconds + 1);
    }, 1000);

  }, [ ]);

  return (
    <span>You have been seeing this component since {seconds} seconds.</span>
  );
};
```

```jsx
import { useEffect, useState } from "react";

export const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prevSeconds => prevSeconds + 1);
    }, 1000);

  }, [setSeconds]); // actually not necessary since setters are stable 

  return (
    <span>You have been seeing this component since {seconds} seconds.</span>
  );
};
```

```jsx
import { useEffect, useState } from "react";

export const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prevSeconds => prevSeconds + 1);
    }, 1000);

  }, []);

  return (
    <span>You have been seeing this component since {seconds} seconds.</span>
  );
};
```


```jsx
import { useEffect, useState } from "react";

export const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prevSeconds => prevSeconds + 1);
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  return (
    <span>You have been seeing this component since {seconds} seconds.</span>
  );
};
```
````

---
layout: two-cols
---

# You might not need an effect 🙅

<div mr-5>

```jsx
// 🔴 extra state + effect = extra render
const [fullName, setFullName] = useState("");

useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);
```

</div>

<v-click>

Only use effects to **sync with something outside of React**: timers, subscriptions, browser APIs, …

</v-click>

::right::

<div mt-14>

```jsx
// ✅ just calculate it during render
const fullName = firstName + " " + lastName;
```

</div>

<div v-click mt-10 text-sm>

ℹ️ In development, `<StrictMode>` runs every effect **twice** (setup → cleanup → setup).
If that breaks your component, the cleanup function is missing.

</div>

<small abs-br m-6>see also [react.dev/learn/you-might-not-need-an-effect](https://react.dev/learn/you-might-not-need-an-effect)</small>
