---
layout: section
transition: view-transition
---
# React hooks 🪝 {.inline.view-transition-title}

---

## React hooks 🪝 {.inline.view-transition-title}

functions starting with `use...`

ℹ️ Only allowed to be used at the top of a component or custom hook.

<div grid grid-cols-2 gap-10>
<div>

**The classics**

* useState
* useReducer
* useEffect
* useRef
* useContext
* useId
* useSyncExternalStore
* ...

</div>
<div>

**New in React 19**

* `use` <small>read a promise or context</small>
* useActionState <small>state of a form action</small>
* useOptimistic <small>show the result before the server answers</small>
* useFormStatus <small>is the parent form submitting?</small>

<div mt-5 text-sm opacity-80>

💡 With the **React Compiler** (stable since v1.0), `useMemo` / `useCallback` are rarely needed: the compiler memoizes for you.

</div>
</div>
</div>

🛠️ Build your own hooks using these built-in ones as primitives

<small abs-tr p-5 opacity-70><logos-angular-icon/> ← Services (shared logic)</small>

---
layout: iframe-right
url: https://usehooks.com/
---

## Use prebuilt hooks

[usehooks.com](https://usehooks.com/)
