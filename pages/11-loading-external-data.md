# Loading external data 🛜

````md magic-move
```jsx
import { useEffect, useState } from "react";

export const PokemonNames = () => {
  const [pokemonData, setPokemonData] = useState(null);

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};
```

```jsx
import { useEffect, useState } from "react";

export const PokemonNames = () => {
  const [pokemonData, setPokemonData] = useState(null);

  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/pokemon?limit=1")
      .then((response) => response.json())
      .then((data) => setPokemonData(data));
  }, []);

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};
```

```jsx
import { useEffect, useState } from "react";

export const PokemonNames = () => {
  const [pokemonData, setPokemonData] = useState(null);

  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/pokemon?limit=1")
      .then((response) => response.json())
      .then((data) => setPokemonData(data));
  }, []);

  if (!pokemonData) {
    return <span>Loading ...</span>;
  }

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};
```

```jsx
import { useEffect, useState } from "react";

export const PokemonNames = () => {
  const [pokemonData, setPokemonData] = useState(null);
  const [isError, setIsError] = useState(false);

  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/pokemon?limit=1")
      .then((response) => response.json())
      .then((data) => setPokemonData(data))
      .catch(() => setIsError(true));
  }, []);

  if (isError) {
    return <span>Could not fetch them all 😭</span>;
  }

  if (!pokemonData) {
    return <span>Loading ...</span>;
  }

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};
```

```jsx
import { useEffect, useState } from "react";

export const PokemonNames = () => {
  const [pokemonData, setPokemonData] = useState(null);
  const [isError, setIsError] = useState(false);

  useEffect(() => {
    const controller = new AbortController();

    fetch("https://pokeapi.co/api/v2/pokemon?limit=1", { signal: controller.signal })
      .then((response) => response.json())
      .then((data) => setPokemonData(data))
      .catch((error) => {
        if (error.name !== "AbortError") setIsError(true);
      });

    return () => controller.abort(); // cancel if the component is gone
  }, []);

  if (isError) {
    return <span>Could not fetch them all 😭</span>;
  }

  if (!pokemonData) {
    return <span>Loading ...</span>;
  }

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};
```
````

<small abs-tr p-5 opacity-70><logos-angular-icon/> ← `HttpClient` / `httpResource`</small>

---

# Loading external data with `use()` ⏳

React 19: read a promise directly, let `<Suspense>` show the loading state

```jsx {all|1-2|5|13-15|all}
// create the promise outside of the component (not on every render!)
const pokemonPromise = fetch("https://pokeapi.co/api/v2/pokemon?limit=1").then((r) => r.json());

const PokemonCount = ({ pokemonPromise }) => {
  const pokemonData = use(pokemonPromise); // suspends until resolved

  return <span>There are currently {pokemonData.count} different Pokémon</span>;
};

export const App = () => {
  return (
    <ErrorBoundary fallback={<span>Could not fetch them all 😭</span>}>
      <Suspense fallback={<span>Loading ...</span>}>
        <PokemonCount pokemonPromise={pokemonPromise} />
      </Suspense>
    </ErrorBoundary>
  );
};
```

<v-click>

⚠️ No caching, refetching or retries: for real apps use a library or framework

</v-click>

<small abs-br m-6>see also [use 🪝](https://react.dev/reference/react/use) · `ErrorBoundary` from [react-error-boundary](https://github.com/bvaughn/react-error-boundary)</small>

---
layout: iframe-right
url: https://tanstack.com/query/latest
scale: 0.8
---

# TanStack Query

[tanstack.com/query](https://tanstack.com/query/latest)

Deals with all issues around querying data.

<v-clicks>

- Caches calls so they aren't executed twice
- Can automatically retry failed calls
- Can automatically refetch
  - after data is stale
  - users focus the window again
  - network connection is available again
- Also handles mutations (`POST`, `PUT`, etc.)
- Provides nice dev tools

</v-clicks>
