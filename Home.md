#Development Guide

## Feature Development

- Create feature folder in modules folder.
- Add a module to the folder named 'feature.module.js' and specify any dependencies
```javascript
   (function() {
     'use strict';

     angular
       .module('app.feature', [
         'app.core'
       ]);
   })();
```
- Create any config or run blocks, if necessary.
- Create views, controllers, services that are needed.
- Add state(s) to route config with specific view(s) and controller(s).