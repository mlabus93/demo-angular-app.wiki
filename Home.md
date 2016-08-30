#Development Guide

## Feature Development

1. Create feature folder in modules folder.
2. Add a module to the folder named 'feature.module.js' and specify any dependencies
```javascript
   (function() {
     'use strict';

     angular
       .module('app.feature', [
         'app.core'
       ]);
   })();
```
3. Create any config or run blocks, if necessary.
4. Create views, controllers, services that are needed.
5. Add state(s) to route config with specific view(s) and controller(s).
