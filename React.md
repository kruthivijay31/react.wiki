# React
* Declarative, component-based, efficient and flexible JS library to build UI. 
* Irrespective of tech stack react works, support server-side rendering, and mobile using react native
* Render a UI and responds to events. 
* V in MVC.
* Generate DOM using function calls.
* Generally in JS apps, we need to see what data changed and imperatively update the entire DOM. But with react, when a component is first initialized, render method is called which returns a light representation of UI to be displayed. When data is changed, the same method is called and react diffs the return value from the previous call and new one and generates a minimal set of changes to be applied to DOM. This process is called as **reconciliation**.
* The data returned from render is neither a string nor a DOM node — it’s a lightweight description of what the DOM should look like.
* Generating DOM using JS concerns **XSS (cross-site scripting)** e.g. string concatenation. React DOM lightweight library creates a description of DOM easily, makes safe to generate a description for the DOM.
* Re-rendering on every change makes things simple guaranteed up-to-date data. No data-binding, no dirty-checking
* **Data binding** in **AngularJS** is the synchronization between the model and the view. When data in the model changes, the view reflects the change, and when data in the view changes, the model is updated as well. 2-way binding.
## [Component VS Template](https://reactjs.org/blog/2013/06/05/why-react.html)
* Controller logic and template are tied together using **View Model**.
* Since the display logic is tightly coupled to the template, changes are cascading.
* Template separate technology, not a concern as JS and markup are doing the same thing, handle the event and render data.
e.g. handlebar (templating language), uses partials for reusing the code by creating shared templates.
If you want to make a change to the template then we need to track down all the parents using this template to make sure nothing is broken.
```html
<p>{{firstname}} {{lastname}}</p>
```
# React Component
* A small isolated piece of code. Highly cohesive reusable building block for UIs, loosely coupled with other components. Similar to legos.
* Uses abstraction(methods - _handleSubmit_), composition(using components to create components - _TodoApp is composed of TodoList_), and expressions(use expression inside component e.g. _{'Add #' + (this.state.items.length + 1)}_) of JS.
* React uses components to separate the concerns. Isolated complexity into separate components. 
* Unit testable
* Don't write spaghetti code, keep components small and simple. Put only display logic and handle model validation, fetching and data access code in a separate file. 
* When the data changes react re-renders the entire component.
* Functions that take parameters(props) and output description of UI. The idempotent function produces the same results every time its called.
* Class or function
## [Create Components](https://reactjs.org/docs/thinking-in-react.html)
* UI and data models tend to adhere to the same information architecture
* Separate UI into components, where each component matches one piece of the data model. Single responsibility.
# React Element
* Render returns react element
* Lightweight description of what to render
# Render
* Returns a _description_ of what to display on the screen
# Props
* The component takes in params called props(properties)
# JSX
* Special syntax, an extension of JS. 
* Optional preprocessor with HTML like syntax. 
* Takes expressions that look like HTML and convert it into function calls.
* Easy to write, making it easy for designers to contribute.
## Separation of Concerns
* Design principle to separate computer programs into distinct sections where each section addresses a separate concern 
* Reduce coupling and increase cohesion
* **Coupling** - dependency between modules makes it hard to maintain, scale or enhance code.
* **Cohesion** - Modules belong together each module taking care of separate concerns. Simplified and easy to maintain. Reuse and independent development.
* Represents **S** of SOLID principle - single responsibility
* Module that embodies SoC is called a **module**. Modular.
* Modularity is achieved through encapsulation. Information is hidden inside code with a well-defined interface. 

## [Return multiple elements](https://flaviocopes.com/jsx-return-multiple-elements/)
* Wrap it using div or
* Use an array or
* Use Fragment - same as div but doesn’t appear on dom

# Reference:
- [React Rethinking Best Practices](https://www.youtube.com/watch?v=x7cQ3mrcKaY)
- [Complete Intro to React v5](https://btholt.github.io/complete-intro-to-react-v5/), [github](https://github.com/btholt/complete-intro-to-react-v5)
