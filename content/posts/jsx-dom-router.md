---
title: Defining A Router For JSX DOM
date: 2026-12-14
tags:
- jsx
- dom
categories:
- technical-tools
---

## Problem Statement

I've been [playing with JSX and DOM](/tags/jsx) and now want to navigate between views in my single-page app (SPA). I want the convenience of routes like `/items/:id`, the ergonomics of JSX, the maintainability of default browser behavior, and support for fine-grained DOM updates.

Configuration like this is the most straightforward for me:

```js
routes = {
  '/items/:id': ({id}) => {/* runs when route matched */}
}
```

But given the thing I want to render is JSX, defining the configuration in JSX is easier on my eyes:

```jsx
<main>
  <Router>
    <Route path="/items/:id"
      render={({id}) => <ItemView id={id}/>}/>
  </Router>
</main>
```

I also want to be able to define links with minimal fuss:

```html
<a href="/items/123">View item 123</a>
```

There are a billion existing routers, so if I'm not going to use one of them, the alternative better be really straightforward.

I see a few options:
1. adapt standard hash link handling for use as app navigation
2. adapt standard relative path link handling for use in a single-page app
3. find a router that plays well with the JSX DOM approach I like

## Solution

Standard hash link handling most closely meets my goals. My app runs in a single page, and hash links are typically how I would navigate within a page. In other words, the default handling for hash links is to stay in the page, which is what I want.

The problem is the simplest routing logic builds on standard URL handling and that treats everything after the hash as a single string, complicating path matching. For example, default parsing doesn't see `page` in `#/items?page=2` as a search param. So, the work is to treat hash fragments as "sub-URLs" I can match routes to.

```jsx
export function Route({ path, render }) {
    return { path, render }
}
 
// Provides routing based on "sub-URLs" in the hash.
export function Router({ children, win = window }) {
    const slot = <div style={{ display: "contents" }} />
 
    const routes = [children]
        // Flattens children that evaluated to nested arrays.
        .flat(Infinity)
        // Filters children that evaluated to falsy values.
        .filter(Boolean)
        // Maps paths to URLPatterns.
        .map(({ path, render }) => {
            const pathname = path.startsWith("/") ? path : `/${path}`
            return {
                pattern: new URLPattern({ pathname }),
                render
            }
        });
 
    function extractSubUrl(hash) {
        let pathname = hash.startsWith("#")
            ? hash.slice(1)
            : hash
 
        if (!pathname.startsWith("/")) {
            pathname = `/${pathname}`
        }
 
        return new URL(pathname, "https://hash.invalid")
    }
 
    function renderMatch() {
        const { pathname, searchParams } = extractSubUrl(win.location.hash)
        for (const { pattern, render } of routes) {
            const match = pattern.exec({ pathname })
            if (match) {
                const pathParams = match.pathname.groups ?? {}
                slot.replaceChildren(render(pathParams, searchParams))
                return
            }
        }
    }
 
    win.addEventListener("hashchange", renderMatch)
    renderMatch()
 
    return slot
}
```

Example usage:

```jsx
function List({ store }) {
    const items = store.list().map((text, id) => <li data-id={id}>
        <a href={`#/items/${id}`}>{text}</a>
    </li>)
```

Pros:
- Builds on standard `a` tags
- Builds on standard `hashchange` handling
- Supports fine-grained updates by only replacing children under the router.

Cons:
- Requires `#` in links, though the same is true for normal hash links
- Fakes path-based routing
- Hash-based routing is an old technique, superseded by popstate-based routing, so there may be other modernizations this misses

## Alternatives Considered

### React Router

[React Router](https://reactrouter.com/home) is the most well-established JSX-based router. React mainly uses vdom, so that's a bigger blocker, but it's a good reference.

Pros:
- Mature and widely used
- Implements many intuitive patterns , like `<Router>`, `<Route>` and `<Link>`
- Has a `HashRouter` version

Cons:
- Depends on React

### SolidJS Router

[SolidJS' router](https://docs.solidjs.com/routing/solid-router) is created using imperative configuration and then referenced using JSX:

```jsx
export const Router = createRouter({
  routes: [
    { path: "/", component: lazy(() => import("./pages/Home")) },
    { path: "/products/:id", component: lazy(() => import("./pages/Product")) },
    { path: "*404", component: lazy(() => import("./pages/NotFound")) },
  ],
});
 
export const { paths } = Router;
 
...
 
export default function App() {
  return (
    <Router>
      {(props) => (
        <>
          <header>
            <a href={paths()}>Store</a>
            <a href={paths.products("mug")}>Featured</a>
          </header>
          <Loading fallback={<main>Loading…</main>}>
            <main>{props.children}</main>
          </Loading>
        </>
      )}
    </Router>
  );
}
```

Pros:
- Kind of the best of both the imperative configuration I find intuitive as well as the declarative JSX I find ergonomic
- The `paths` export answers a side question I had of how to make products of the router available elsewhere in the app. For example, if I wanted to define a `Link` element for navigating to a route.
- Builds on standard `a` tags
- Solid is all about JSX and fine-grained updates.

Cons:
- Depends on use of Solid

### PageJS

The React and Solid routers depend on their respective frameworks. For comparison, [PageJS](https://github.com/visionmedia/page.js) is a standalone router that maps paths to callbacks.

Pros:
- Comes from the same folks behind Express
- Explicitly a client-side router
- No framework dependency

Cons:
- Focuses on matching paths. For example, the `ctx` passed to the callback doesn't include `searchParams`
- Does a bit more than I need, like `page(path)` serving as a `navigate` function
- The last update was six years ago. If that indicates stability, it can be a good thing, but we now have functionality like `URLPattern`, for example.

### PopState-Based Router With Link Elements

This is the main way to emulate path-based navigation in a SPA. We literally use paths, but then intercept default navigation so we don't leave the page. The approach below uses a custom `app:navigate` event to decouple clicks on links from the router logic.

```jsx
export function Route({ path, render }) {
    ... // As above
}
 
export function Router({ children, win = window }) {
    const slot = <div style={{ display: "contents" }} />
 
    const routes = ... // As above
 
    function renderMatch() {
        // Note route parsing is simply URL construction
        const url = new URL(win.location.href);
        for (const { pattern, render } of routes) {
            const match = pattern.exec(url)
            if (match) {
                const pathParams = match.pathname.groups ?? {}
                slot.replaceChildren(render(pathParams, url.searchParams))
                return
            }
        }
    }
 
    win.addEventListener("app:navigate", (e) => {
        window.history.pushState(null, "", e.detail.href);
        renderMatch();
    });
 
    win.addEventListener("popstate", renderMatch)
 
    renderMatch()
 
    return slot
}
 
export function Link({ href, children }) {
    function handleClick(e) {
        e.preventDefault();
        window.dispatchEvent(new CustomEvent("app:navigate", { detail: { href } }));
    }
    return <a href={href} onClick={handleClick}>{children}</a>
}
```

Usage:

```jsx
function List({ store }) {
    const items = store.list().map((text, id) => <li data-id={id}>
        <Link href={`/items/${id}`}>{text}</Link>
    </li>)
...
```

Pros:
- Route paths are actual paths, not hashes masquerading as paths, which enables `URL` and `URLPattern` to work with minimal transformation
- Explicit opt-in, rather than the global opt-out described below

Cons:
- `a` tag default behavior must be intercepted
- Referencing the DOM under the `Link` abstraction breaks the abstraction. For example, if I want fine-grained updates for the link text, I need to either reference the nested `a` tag, or make the `Link` element reactive.

### Global Click Handler Instead Of Link Elements

SolidJS' router made me curious about what's required to enable apps to use standard `a` tags instead of custom `Link` elements. I didn't dig too deeply, but AI generated a sketch:

```js
// As above
...
function handleClick(event) {
    if (
      event.defaultPrevented ||
      event.button !== 0 ||
      event.metaKey ||
      event.ctrlKey ||
      event.shiftKey ||
      event.altKey
    ) {
      return;
    }
 
    // Find nearest <a> with an href even if a child element (like <span> or <svg>) was clicked
    const anchor = event.target?.closest?.("a[href]");
    if (!anchor) return;
 
    const target = anchor.getAttribute("target");
    if (
      (target && target !== "_self") ||
      anchor.hasAttribute("download") ||
      anchor.hasAttribute("data-native")
    ) {
      return;
    }
 
    const nextUrl = new URL(anchor.href, win.location.href);
    if (nextUrl.origin !== win.location.origin) return;
 
    // Skip if only the hash changed on the same document path + query
    const currentUrl = new URL(win.location.href);
    if (
      nextUrl.pathname === currentUrl.pathname &&
      nextUrl.search === currentUrl.search &&
      nextUrl.hash !== currentUrl.hash
    ) {
      return;
    }
 
    event.preventDefault();
    win.history.pushState(null, "", nextUrl.pathname + nextUrl.search + nextUrl.hash);
    renderMatch();
  }
doc.addEventListener("click", handleClick);
...
```

Pros:
- Exposes the DOM more directly than a `Link` element, ie I can just use `a` tags

Cons:
- Handling edge cases in the click interceptor requires more LOC than the router

## Conclusion

Hash-based navigation is archaic, but it enables the least deviation from standard concepts and default handling. Mapping that to JSX is trivial. Fine-grained updates are implicitly supported at the level of routes.

This looks great:

```jsx
<main>
  <Router>
    <Route path="/items"
      render={() => <ItemList/>}/>
    <Route path="/items/:id"
      render={({id}) => <ItemView id={id}/>}/>
    <Route path="/*"
      render={() => <NotFound/>}/>
  </Router>
</main>
```

```html
<a href="#/items">List items</a>
<a href="#/items/123">View item 123</a>
```
