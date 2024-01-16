# Quality Assurance
> Code practices to ensure Clean Code

## Code Documentation
> Use consistent documentation for code.
- Functions should be documented with Purpose, Pre-Conditions, Post-Conditions

## Functions
> Use consistent function types to prioritize readability. Arrow functions will be used almost everywhere

### Traditional Functions (`function`)
Use in:
- **Global Scope**: utility classes, standalone classes
- Object constructors (`class`): creating new objects
- Function names are important

### Arrow Functions (`=>`)
Use in:
- **Local Scopes**: callbacks, short functions, maps, foreach
- **Asynchronous Operations**: promises, async/wait
- **Functional Components in React**: components without state or lifecycle methods