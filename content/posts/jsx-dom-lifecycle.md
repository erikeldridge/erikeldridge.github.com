---
title: Adding Lifecycle Callbacks To JSX DOM
date: 2026-12-09
tags:
- jsx
- dom
categories:
- technical-tools
---

# Context

I like the [lifecycle callbacks provided by standard custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements#custom_element_lifecycle_callbacks), though I am annoyed there isn't one for DOM creation. For comparison, Solid's provides [`onMount`](https://v1.solidjs.com/reference/lifecycle/on-mount), and [LitElement](https://lit.dev/docs/api/LitElement/) defines a `render` method and caches the output.

I also like JSX's pure function elements, both for their simplicity and for the fact they're implicitly the DOM creation callback, since they create the DOM.

So, what I'm missing is an equivalent to `connectedCallback` and `disconnectedCallback` in a pure function element. For example, I want to be able to subscribe to events when an element is connected and unsubscribe when it's removed.

## Solid onMount

Solid's `onMount` is close to the functionality I want, but it's called only when an element is attached to a parent, irrespective of whether that parent is connected to the DOM.

## JSX onEvent

DOM elements have event listeners, like `onclick`. JSX does a good job exposing these conveniently. It's one of my favorite features. For example:

```jsx
function ClickyButton(){
  return <button onClick={...}>Click me</button>
}
```

Could an element listen for lifecycle events too? Sort of!

## Custom Elements

All elements have an `isConnected` property, but unfortunately only custom elements have a way to listen for changes to connectivity, using the lifecycle callbacks mentioned above.

I could build on custom elements, but then I'd need other helpers, some supplied by Lit, and in the end I don't need the custom tag, which is the whole point of custom elements, so I'll stick with my simple JSX DOM approach.

## MutationObserver

The standard `MutationObserver` provides a way to listen for the addition and removal of DOM nodes. This isn't exactly the same as custom element connection and disconnection, but it's close. I can track the connection state independently and then check that state when a node is added or removed to see if the connection state has changed.

For example:

```js
const connectedState = new WeakMap();

// Extracts unique nodes from list of mutations,
// since nodes may be removed and added in the same
// mutation event.
function mutatedNodes(mutations) {
    const nodes = new Set()
    for (const mutation of mutations) {
        for (const node of mutation.removedNodes) {
            nodes.add(node);
        }
        for (const node of mutation.addedNodes) {
            nodes.add(node);
        }
    }
    return nodes
}

// Generates nodes flagged with attribute from given list of roots.
function* listeningNodes(nodes) {
    for (const node of nodes) {
        // Ignores nodes, like text nodes, that can't host
        // attributes or children.
        if (!node.hasAttribute) {
            continue
        }

        if (node.hasAttribute('data-lifecycle')) {
            yield node;
        }

        yield* node.querySelectorAll('[data-lifecycle]');
    }
}

function dispatchEventOnChange(node) {
    const isConnected = node.isConnected;
    const wasConnected = connectedState.get(node);
    // Exits early if no change
    if (wasConnected === isConnected) return;
    connectedState.set(node, isConnected);
    const eventName = wasConnected ? "disconnected" : "connected"
    node.dispatchEvent(new Event(eventName));
}

export function observeLifecycle(root) {
    const observer = new MutationObserver((mutations) => {
        for (const node of listeningNodes(mutatedNodes(mutations))) {
            dispatchEventOnChange(node)
        }
    });
    observer.observe(root, { childList: true, subtree: true });
}
```

The example above benefits from a small change to the [JSX transformer](../jsx-dom):

```js
...
  for (const [key, value] of Object.entries(props)) {
    ...
    if (/^on[A-Z]/.test(key) && typeof value === 'function') {
      const eventName = key.slice(2).toLowerCase()
      el.addEventListener(eventName, value)
      // NEW
      if (["connected", "disconnected"].includes(eventName)) {
        el.setAttribute('data-lifecycle', '')
      }
...
```

This slightly couples the transformer and observer logic, but the alternatives are to trigger events on all nodes, or unconditionally set all event names as attributes, both of which seem excessively noisy.

## Usage

Here's how I start observing in my `main.jsx`:

```jsx
const root = document.querySelector('#app')
 
// NEW
observeLifecycle(root)
 
const store = new MemStore()
root.append(<Main store={store} />)
```

Here's how I use the callbacks in an element:

```jsx
function List({ store }) {
    const items = store.list().map((text, id) => <li data-id={id}>{text}</li>)
    const list = <ul>{items}</ul>
    function handleUpdate(id) {
        const item = list.querySelector(`li[data-id="${id}"]`)
        item.textContent = store.get(id)
    }
    let unsubscribe;
 
    // NEW
    function handleConnected() {
        unsubscribe = store.onUpdate(handleUpdate)
    }
    function handleDisconnected() {
        unsubscribe?.();
        unsubscribe = null;
    }
    return <section
      {/* NEW */}
      onConnected={handleConnected}
      onDisconnected={handleDisconnected}>
        <h1>List</h1>
        {list}
    </section>
}
```

To complete the example, I see these callbacks called when I toggle views using a router:

```jsx
function Main({ store }) {
    return (
        <main>
            <Router>
                <Route path="/"
                    render={() => <List store={store} />} />
                <Route path="/items/:id"
                    render={({ id }) => <View id={id}
                        store={store} />} />
            </Router>
        </main>
    )
}
```

There are no lifecycle-specific changes to `Main`. It just demonstrates a case of nodes connecting and disconnecting.

## Additional Alternatives Considered

I mentioned `onMount` and custom elements above, but there were a few other patterns I looked at:
1. Enable pure function elements to return an object containing lifecycle callbacks
2. Set callbacks on element DOM
3. Register lifecycle callbacks using an injected dependency
4. Use [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) rather than `MutationObserver`

### Returning An Object

Example:

```jsx
function List(){
  ...
  const el = <ul>{items}</ul>
  function onConnected(){ ... }
  function onDisconnected(){ ... }
  return {
    el,
    onConnected,
    onDisconnected
  }
}
```

Pros:
* Self-documenting

Cons:
* Introduces a new way to listen for DOM events
* Reduces the simplicity of a pure function element by complicating return value
* Still requires external logic to call the callbacks

### Callbacks On DOM

Example:

```jsx
function List(){
  ...
  const el = <ul>{items}</ul>
  el.onConnected = 
  el.onDisconnected = () => { ... }
  return el
}
```

Pros:
* Avoids complicating return value

Cons:
* Introduces a new way to listen for DOM events
* Slightly reduces the simplicity of a pure function element by requiring an intermediate reference (`el` in the example) 
* Still requires external logic to call the callbacks

### Injected Dependency

Example:

```jsx
function List({lifecycleObserver}){
  ...
  const el = <ul>{items}</ul>
  lifecycleObserver.observe(el, {
    onConnected : () => { ... },
    onDisconnected : () => { ... }
  })
  return el
}
```

Pros:
* Self-documenting
* Consistent with dependency injection pattern

Cons:
* Introduces a new way to listen for DOM events
* Slightly reduces the simplicity of a pure function element by requiring an intermediate reference (`el` in the example)
* Still requires external logic to call the callbacks

### Intersection Observer

The `IntersectionObserver` concerns visibility, not connectedness, so it's orthogonal to the way lifecycle callbacks are defined.

Cons:
* Concerns visibility, which is a lower priority than connectedness
* Only tracks a single element relative to a root node

## Conclusion

In the spirit of minimalism, consistency with JSX's pure function and event-listening patterns seems best:

```jsx
function ClickyButton(){
  return <button
    onClick={...}
    onConnected={...}>
    Click me
  </button>
}
```

Using a `MutationObserver` enables me to listen for DOM addition and removal events, and in response check for changes to connectedness of listening nodes.
