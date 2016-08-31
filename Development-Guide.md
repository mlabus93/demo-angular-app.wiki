## Feature Development

- Create feature folder in modules folder.
- Add a module to the folder named 'feature.module.js' and specify any dependencies
```javascript
   (function() {
     'use strict';

     angular
       .module('app.home', [
         'app.core'
       ]);
   })();
```
- Create any config or run blocks, if necessary.
- Create views, controllers, services that are needed.
```html
   <!-- home.html -->
   <h1>Home View<h1>
   <p>{{ HomeCtrl.description }}</p>
```
```javascript
   // home.ctrl.js
   (function() {
     'use strict';

     angular
       .module('app.home')
       .controller('HomeCtrl', HomeCtrl);

     HomeCtrl.$inject = ['HomeSvc'];
     function HomeCtrl(HomeSvc) {
       var vm = this;
       vm.description = '';
       
       activate();

       function activate() {
         HomeSvc.setDesc().then(function(data) {
           vm.description = data;
         }
       }
     }
   })();
```
```javascript
   // home.svc.js
   (function() {
     'use strict';

     angular
       .module('app.home')
       .factory('HomeSvc', HomeSvc);

     HomeSvc.$inject = ['$http', 'ExceptionSvc'];
     function HomeSvc($http, ExceptionSvc) {
       var service = {
         setDesc: setDesc
       };
       return service;

       function setDesc() {
         return $http.get('/description.json')
           .then(getDescComplete)
           .catch(ExceptionSvc.catcher('failed to get description'));

         function getDescComplete(response) {
           return response.data;
         }
       }
     }
   })();
```
- Add state(s) to route config with specific view(s) and controller(s).
```javascript
   // routes.config.js
   $stateProvider
     .state('app.home', {
       url: '/home',
       templateUrl: RouteHelper.config.basepath('home/home.html'),
       controller: 'HomeCtrl',
       controllerAs: 'HomeCtrl'
     });
```
- Write unit tests for the controller and service and update the routes unit test. Ideally, for BDD/TDD, you should write your tests first and then write your controllers/services to pass the tests, refactoring along the way.
```javascript
   // home.ctrl.spec.js
   describe('HomeCtrl', function() {
     var $controller, vm, HomeSvc, $scope, deferred;

     beforeEach(module('app.home'));
     beforeEach(inject(function(_$controller_, _HomeSvc_, _$rootScope_, _$q_) {
       $scope = _$rootScope_.$new();
       $controller = _$controller;
       HomeSvc = _HomeSvc_;
       deferred = _$q_.defer();

       spyOn(HomeSvc, 'setDesc').and.returnValue(deferred.promise);

       vm = $controller('HomeCtrl', {
         $scope: $scope,
         HomeSvc: HomeSvc
       });
     }));

     it('should be defined', function() {
       expect(vm).toBeDefined();
     });

     it('should have a description of "testing"', function() {
       deferred.resolve('testing');
       $scope.$apply(); // runs a digest cycle to trigger promise resolution
       expect(vm.description).toBe('testing');
     });
   });
```