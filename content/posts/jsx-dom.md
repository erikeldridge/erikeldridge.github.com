---
title: Transforming JSX To DOM
date: 2026-12-08
tags:
- jsx
- dom
- toolkit
categories:
  - technical-tools
---

# Context

I've been enjoying the exploration of a minimal transformation from JSX to DOM elements. My main motivation is that [JSX is great for unified UX development](./jsx), but it needs to somehow be transformed into DOM that's injected into the page. Many frameworks do this, React being the first, but since I'm focused on low-end devices, I'm interested in minimizing runtime cost. I prefer a one-time render with targeted updates to using virtual dom to minimize updates. Additionally, I find many frameworks' state management confusing when layered on my own data management. So, this post describes a simplistic JSX to DOM transformation I find easy to reason about.

Caveat: this is both a hobby project and a work-in-progress.

# The Transformer

While poking around for a JSX-to-DOM transformer, AI trivially generated one:
```js
export function Fragment({ children = [] }) {
  const fragment = document.createDocumentFragment();
  children.forEach(child => append(fragment, child));
  return fragment;
}
 
export function h(type, props, ...children) {
  props ??= {}
 
  if (typeof type === 'function') {
    return type({ ...props, children })
  }
 
  const el = document.createElement(type)
 
  for (const [key, value] of Object.entries(props)) {
    if (key === 'key' || key === 'ref' || value == null) continue
    if (/^on[A-Z]/.test(key) && typeof value === 'function') {
      el.addEventListener(key.slice(2).toLowerCase(), value)
    } else if (key === 'className') {
      el.setAttribute('class', value)
    } else if (key === 'style' && typeof value === 'object') {
      Object.assign(el.style, value)
    } else if (typeof value === 'boolean') {
      if (value) el.setAttribute(key, '')
    } else {
      el.setAttribute(key, value)
    }
  }
  children.forEach(child => append(el, child))
  return el
}
 
function append(parent, child) {
  if (Array.isArray(child)) {
    child.forEach(item => append(parent, item))
  } else if (child instanceof Node) {
    parent.append(child)
  } else if (child != null && typeof child !== 'boolean') {
    parent.append(document.createTextNode(String(child)))
  }
}
```

I see many packages in NPM named something like "jsx-to-dom", perhaps because it's so easy to produce the code now, but I found it confusing, so I just put the code above in a file called `jsx-transformer.js`.

## Vite Config

Vite (version 8) provides a simple way to plug it in via `vite.config.js`:

```js
import { defineConfig } from 'vite'
 
export default defineConfig({
    oxc: {
        jsx: {
            runtime: 'classic',
            pragma: 'h',
            pragmaFrag: 'Fragment',
        },
        jsxInject: `import { h, Fragment } from '/jsx-transformer.js'`,
    }
})
```

## Usage

In my `main.jsx`:

```jsx
function MyApp() {
    return (
        <main>
            Hello
        </main>
    )
}
 
document.querySelector('#app').append(<MyApp />)
```

## Conclusion

I really like it when the code is so simple it almost feels native.
