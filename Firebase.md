# Setting up firebase

Add the following two scripts to index:
```html
<script src="https://cdn.firebase.com/js/client/2.2.4/firebase.js"></script>
<script src="https://cdn.firebase.com/libs/angularfire/1.1.2/angularfire.min.js"></script>
```

Require `'firebase'` in `app.js`:
```javascript
angular.module('starter', ['ionic', 'starter.controllers', 'starter.services', 'firebase'])
```

Require `'firebase'` in `controllers.js`:
```javascript
angular.module('starter.controllers', ['firebase'])
```

# Adding to the database 
## FirebaseArray

#####Create a factory that returns the array: 
```javascript
.factory('QuestionFactory', ['$firebaseArray', function($firebaseArray) {
  var itemRef =  new Firebase('https://<name>.firebaseio.com/<name_of_array>');
  return $firebaseArray(itemRef);
}])
```

#####Require it in the controller and add new data with `$add`:
```javascript
.controller('QsCtrl', function($scope, QuestionFactory) {

  $scope.items = QuestionFactory;

  $scope.addQuestion = function(){
    $scope.items.$add({
    question: $scope.items.question,
    answer: $scope.items.answer,
    date: Date.now(),
    interval: 5 * 1000
    });
  };
```

#####In the html:

   To grab data:
 ```html
 <div class="list list-inset">
   <label class="item item-input">   
     <input type="text" placeholder="Question" ng-model="items.question">
   </label>
 </div>
 ```

   To submit:
```html
 <button ng-click="addQuestion()" class="button button-block button-assertive">Submit</button>
```

## FirebaseObject

#####Create a factory that returns the object: 

```javascript
.factory('<name_of_factory>', ['$firebaseObject', function($firebaseObject) {
  var itemRef =  new Firebase('https://<database_name>.firebaseio.com/<table_key>/<obejct_key>');
  return $firebaseObject(itemRef);
}])
```

#####Require it in the controller and pull out the value after loading

```javascript
.controller('<name_of_controller>', function(<name_of_factory>) {
    <name_of_factory>.$loaded().then(function() {
    $scope.<name_of_varaible_in_view> = <name_of_factory>.$value
  })
})
```
Put `{{<name_of_variable_in_view>}}` in the html view where you want it to appear

## Updating data

```javascript
  var itemRef =  new Firebase('https://<database_name>.firebaseio.com/<table_key>');
  itemRef.update({<new_data_object>})
```

## Snapshot

To update a view you need to get a snapshot of the database

```javascript
var itemRef =  new Firebase('https://<database_name>.firebaseio.com/<table_name>');

// In your function call
itemRef.on("value", function(snapshot) {
      allData = (snapshot.val());
      $scope.<variable_name> = allData.<key_name>;
    });
```

#####Other stuff:
 
   To get the id of an array object use: 
```javascript
item.$id
```
 
   To get an array object through an object id:
```javascript
var list = QuestionFactory;
list.$getRecord(item.$id);
```

# Links
### Firebase Website
* [AngularFire Library](https://www.firebase.com/docs/web/libraries/angular/api.html#angularfire)
* [Firebase-Ionic Start Guide](https://www.firebase.com/docs/web/libraries/ionic/guide.html)
* [Firebase Examples and Code Snippets](https://www.firebase.com/docs/web/recipes.html)
* [Best Practices for FirebaseArrays (Part 1)](https://www.firebase.com/blog/2014-04-28-best-practices-arrays-in-firebase.html)
* [Best Practices for FirebaseArrays (Part 2)](https://www.firebase.com/blog/2014-05-06-synchronized-arrays.html)
* [Examples of FirebaseArrays](https://github.com/katowulf/Firebase.getAsArray)
* [Firebase http requests & API usage](https://www.firebase.com/docs/rest/api/)

### Testing
* [Testing Examples - Firebase Team](https://github.com/firebase/angularfire/tree/master/tests)
* [E2E Testing - firebase-server (substitute firebase) ](https://www.firebase.com/blog/2015-04-24-end-to-end-testing-firebase-server.html)
* [Mockfirebase](https://github.com/katowulf/mockfirebase)
* [Protractor-http-mock](https://github.com/atecarlos/protractor-http-mock)
* [httpbackend](https://github.com/nchaulet/httpbackend)