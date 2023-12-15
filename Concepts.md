# Concepts
This will include concept descriptions and explanations for me to better understand the material

## React.js vs. Next.js
React can be thought of as the **foundation**, while Next.js is an **additional layer** that provides more structure and tools.

### React.js
> JavaScript library for building user-interfaces, particularly **single-page applications** (SPA).
- Will be used to build UI Components, manage state, and handle events

### Next.js
> A React framework that provides a standard way to build React applications and comes with a set of pre-configurations.
- **Server Side Rendering** (SSR) improves performance and SEO of web pages
- **File-Based Routing** where routes are defined by file names in a directory
- Automatic code splitting, static site generation, CSS and SaSS support.

## Babel & Webpack

### Babel
> JavaScript compiler that transforms modern JavaScript & JSX into backwards compatible code for older browsers (e.g. **transpiling**)
- Ensures that our JavaScript code can be run in **any** browser, regardless of its native support for newer JS features.

### Webpack
> Static Module Bundler for JavaScript apps. Builds a dependency graph which **maps** every needed module and generates 1+ bundles.
- Bundles files into smaller, optimized chunks, reducing load time and improving performance
- **Bundling**: takes various assets and combines into fewer files to optimize for web delivery; can include removing whitespace, comments, etc.

## ESLint
> Static Code analysis tool to help catch errors and potential bugs before they happen.
- Enforces consistent coding standards, best practices, and helps catch problematic code.

## MongoDB
> A **NoSQL** database system, specifically known as a **document-oriented** database
- Rich querying language for sorting, filters, indexing
- Designed for large data sets

### NoSQL
> No relationships. Uses various data models: document-oriented, key-value, column-family, graph-based. Scales horizontally and vertically (e.g. rows & columns), where as SQL only scales vertically. Items in the database don't need to have the same structure.

### Document-Oriented
> Data is organized into **collections**. Each document is a self-contained unit of data, represented as a **JSON** like object (BSON)
- Each document within a collection to have its own structure; documents in the same collection can have different fields and data types.
- Each document has a unique ID
- Can also nest documents within documents

### Mongoose
> Object Data Modelling library for MongoDB used to simplify interactions with MongoDB from Node.js applications.
- Can define a **schema** for data (structure of documents); fields, data types, validation rules, default values, etc.
- Can create a **model** based on the schema to interact with the MongoDB collection.
- Can query and perform CRUD