# Using webpack 
This page tries to help you getting started developing and building a `semantic-react` project using Webpack.   
> _Currently, it is a work in progress. Besides minimal steps, a tutorial is planned to be included._   
> _Most of the information is gathered from issues, tutorials and any other people experience._   

Webpack is a great module bundler well suited for big projects. While this comes with some complexity, once you started it will give you benefits on the long run.

For now, these are the minimal first steps:

1. Add the following line to `package.json` file:

```javascript
    dependencies: {
        ...
        "semantic-react": "git+https://github.com/hallister/semantic-react.git"
    }
```

2. Run `npm install` to have this new dependency installed.

3. Use a semantic-react component by importing it using ES6 style:
```javascript
import { Segment } from 'semantic-react';
```

