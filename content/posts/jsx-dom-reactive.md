---
title: JSX DOM Fine-grained Reactivity 
date: 2026-12-09
tags:
- jsx
- dom
- toolkit
categories:
  - technical-tools
---

# Context

This was fun to explore. All apps need to update their view state. I've been [playing with JSX DOM](./jsx-dom) with a high level goal to perform targeted updates in a transparent way.

When using a framework, I find myself having to understand how the framework manages state, and then map that to the way my data logic manages state. React's `useState` and Redux patterns were relatively easy to grok, but they make a lot of sense when paired with vdom to reduce the cost of DOM updates. For fine-grained reactivity, lots of frameworks use the Signal/Effect pattern, which I find confusing. To be clear, I acknowledge these frameworks are production-ready, used by many people, and long-predate my exploration. This post may simply be my way of better understanding things.

For comparison, I prefer an approach where my data logic, the DOM and JSX are all first-class and co-located, even if it is a bit more verbose:

```jsx
function El({countStore}){
  const count = document.createTextNode(0)
  function handleStoreEvent(){
    count.data = countStore.get()
  }
  countStore.subscribe(handleStoreEvent)
  function handleUiEvent(){
    countStore.incr()
  }
  return <button onClick={handleUiEvent}>{count}</button>
}
```

I'll provide more details, comparables and examples below.

## useState

This is what I started with ages ago. For example:

```jsx
function El({countStore}){
  const [count, setCount] = useState(0)
  return <button onClick={setCount(count + 1)}>{count}</button>
}
```

That's great until I want to persist, and then I liked the Redux pattern.

## Redux

A simplified example:

```jsx
// Reducer
 ...
  reducers: {
    increment: state => {
      state.value = countStore.incr()
    },
  }
  ...
 
// View
import { useDispatch } from 'react-redux'
 
function El({count}){
   const dispatch = useDispatch()
	return <button onClick={dispatch(increment()}>{count}</button>
}
 
// Main
render(<El count={countStore.get()}/>)
```

I skipped over the boilerplate for wiring everything up, but the basic idea was events up and props down, which is easy to reason about, but it depends on cheap rerenders and hence vdom. Virtual DOM is great, but it offloads complexity from the developer's build-time to the user's run-time where the device needs to calculate diffs between two versions of the vdom.

## Fine-grained Reactivity

Rather than generating two versions of the vdom and diffing them, we can generate the DOM, track the parts that change, and then directly update those parts as needed. The most general term I'm aware of for this is "fine-grained reactivity". Frameworks approach this in different ways, but I like the general pattern of locating the update logic with the part that's being updated, as opposed to abstracting both behind framework-specific conventions.

The Signal/Effect pattern is one common approach. For example, here's example code from [SolidJS's reactivity docs](https://v1.solidjs.com/concepts/signals#reactivity):

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);
  const increment = () => setCount((prev) => prev + 1);
 
  return (
    <div>
      <span>Count: {count()}</span> {/* Updates when `count` changes */}
      <button type="button" onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

That's straightforward, but if I want to access the value, I need an Effect block, and if I want to track a list of things I need to use a Store instead of a Signal, and so on.

For comparison, Lit takes a different approach by defining Properties and tying them to the view via logic in the `html` template tag. Here's an example from the [intro tutorial](https://lit.dev/tutorials/intro-to-lit/):

```js
@customElement('my-element')
export class MyElement extends LitElement {
  @property()
  version = 'STARTING';
 
  render() {
    return html`
    <p>Welcome to the Lit tutorial!</p>
    <p>This is the ${this.version} code.</p>
    `;
  }
}
```

This is all fine, but it's framework-specific jargon I need to map to the way my data is stored. I also acknowledge these frameworks are production-ready, unlike my toy code, but I do find value in simplistic examples, and would argue less code also means fewer bugs.

## JSX DOM

As an alternative, I like a few ideas:

1. adhering to DOM and JSX primitives
2. using the DOM as the source of UI state
3. using a Redux-like data flow from UI to storage and back

A simplistic example of the first and second ideas:

```jsx
function El(){
  function incr(){
    this.textContent++
  }
  return <button onClick={incr}>0</button>
}
```

The reference to `this.textContent` demonstrates use of standard DOM conventions: `this` is bound to the event target when a named function is used, and `textContent` is the accessor for the button text. Admittedly, this is arcane and breaks the JSX abstraction, but at least it's standard.

Generally, I need to persist a mutation. An example of the third idea from above:

```jsx
// Store
class CountStore(){
  count = 0
  get(){
    return this.count
  }
  incr(){
    return ++this.count
  }
}
 
// View
function El({countStore}){
  function incr(){
    this.textContent = countStore.incr()
  }
  return <button onClick={incr}>{countStore.get()}</button>
}
```

A slightly more realistic example where the store may be updated independently:

```jsx
// Store
class CountStore(){
  ...
  subscribers = new Set()
  ...
  incr(){
    this.count++
    this.subscribers.forEach(s => s())
    return this.count
  }
  subscribe(subscriber){
    this.subscribers.add(subscriber)
    return () => this.subscribers.delete(subscriber)
  }
}
 
function El({countStore}){
  const count = document.createTextNode(countStore.get())
  unsubscribe = countStore.subscribe(() => {
    count.data = countStore.get()
  })
  // call unsubscribe() as needed
  return <button onClick={countStore.incr}>{count}</button>
}
```

Note a handle for the button's `textContent` is now required so it can be updated independently, but a standard DOM `TextNode` appears to be sufficient. Granted, `document.createTextNode` is verbose, but the cost of abstracting it must be balanced with the benefit of sticking with familiar concepts.

I like this because my data logic (`CountStore`) has a first-class presence in the element and the view logic remains DOM and JSX.

## Conclusion

This approach addresses my goal of supporting targeted updates with minimal fuss. A convenience function like `textNode('initial content')` would be more terse, but at this point it isn't worth the indirection.