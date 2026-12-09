---
title: Praise For JSX
date: 2026-12-08
tags:
- jsx
- toolkit
categories:
  - technical-tools
---

# Context

Recently, I've been exploring different base layers for a single-page web app targeting lower-end devices. I've considered [standard custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), [Lit](https://lit.dev/), [Preact](https://preactjs.com/), [SolidJS](https://docs.solidjs.com/) and [Svelte](https://svelte.dev/). Frameworks aside, I keep coming back to [JSX](https://github.com/react/jsx) as a base feature. To be clear, I'm referring to use of JSX by itself and not in the context of a framework.

# Consistent Abstraction

The thing I like most about JSX is how it unifies declarative and imperative browser APIs. This makes web app development feel cohesive, rather than imperative logic layered on a document.

For example, I would could do the following to declare a button click handler using custom elements:

```js
class MyEl extends HTMLElement {
  count = 0;
  connectedCallback(){
    this.innerHTML = `
    <p id="count">${this.count}</p>
    `
    this.querySelector('#count').onclick = e => {
      e.currentTarget.innerText = String(++this.count)
    }
  }
}
```

Note how the markup is declared independently of the click handler.

Lit makes this a little better:
```js
class MyEl extends LitElement {
  @property
  accessor count = 0;
  render(){
    return html`
    <p @click=${e => {++this.count}>${this.count}</p>
    `
  }
}
```

I like the bias toward standards, but note how the element's contents are declared as a string, even though the click handling is imperative logic.

I like JSX the best:
```jsx
function MyEl() {
  let count = 0;
  return (
    <p onClick={e => {
      e.currentTarget.innerText = String(++this.count)
    }>{this.count}</p>
  )
}
```

Note how the declarative and imperative logic coexist in this example.

# Pure Function Elements

JSX has a common pattern of declaring an element using a pure function. For example:

```jsx
function MyEl() {
  return (
    <p>Hello</p>
  )
}
```

I'm a fan of targeted updates over virtual dom and pure functions make it very clear to me what the element's content is.

For comparison, a custom element requires a bit more boilerplate:
```js
class MyEl extends HTMLElement {
  connectedCallback(){
    this.innerHTML = `
    <p>Hello</p>
    `
  }
}
customElements.define("my-el", MyEl);
```

My main issues are 1) I don't need a reusable `<my-el>` abstraction for most of my elements, and 2) `connectedCallback` can be called repeatedly, but I only need to render the content once. 

# Vite Support

I like [Vite](https://vite.dev) as a convenient collection of build and runtime conventions, and [Vite supports JSX natively](https://vite.dev/guide/features#jsx).
