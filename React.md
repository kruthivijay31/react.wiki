# React
* Declarative, efficient and flexible JS library to build UI. 
* Render a UI and responds to events. 
* V in MVC.
* Generally in JS apps, we need to see what data changed and imperatively update the entire DOM. But with react, when a component is first initialized, render method is called which returns a light representation of UI to be displayed. When data is changed, the same method is called and react diffs the return value from the previous call and new one and generates a minimal set of changes to be applied to DOM. This process is called as **reconciliation**.
* The data returned from render is neither a string nor a DOM node — it’s a lightweight description of what the DOM should look like.
## [Component VS Template](https://reactjs.org/blog/2013/06/05/why-react.html)
* Controller logic and template are tied together using **View Model** (Tightly coupled template to display logic)
# React Component
* A small isolated piece of code
* Class or function
# React Element
* Render returns react element
* Lightweight description of what to render
# Render
* Returns a _description_ of what to display on the screen
# Props
* The component takes in params called props(properties)
# JSX
* Special syntax, an extension of JS
* Easy to write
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