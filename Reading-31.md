# React Router

## Types of Routers 

`<BrowserRouter>`
* Used with servers that handle dynamic requests.

`<HashRouter>`
* Used for static websites where a server only serves static files.

### History

Router creates a history object that tracks the current location and remembers websites whenever it changes. Components rely on history object and must be children of the router to receive this state.

### `<App>`

Router only receives one child element. The `<App>` component renders the rest of the application. The App's `<Header>` component has links to navigate the website and a `<Main>` for the rest of the content.

## `<Route>` & `path`

Renders content using a location's pathname. An element rendered by `<Route>` is passed match, location, and history objects as props. 

* A route: 

`<Route path='/roster' />`

Route takes 3 props that define what should be rendered when the path matches: 
* Component 
* Element: inline rendering, paging, extra props, etc.
* Children: function returns a React element. Always renders regardless of path match

### `<Switch>`

Used to group routes. Iterates over child elements and renders the first that matches the pathname.

## Links

Anchor elements would cause a whole page to reload. `<Link>` updates URL and renders content without reloading the whole page. 

`<Link to="/">Home</Link>`

`<Link to="/about">About</Link>`

## Primary Components 

The three types: 

* Routers: `<BrowserRouter>`, `<HashRouter>` 
* Route Matchers: `<Route>`, `<Switch>`
* Navigation: `<Link>`, `<NavLink>`, `<Redirect>`
