# Link
## Jump to relative path
```
window.open('./xxxx');
window.open('../xxxx');
```
## Data URI
```
data:application/octet-stream;base, //base64-encoded-data
```
## Identity operator
"==" : with necesary type conversion
"===" : without any type conversion

## Calling function?
f.apply(null, argument);
Usage of apply allows you to use built-ins functions for some tasks that otherwise probably would have been written by looping over the array values.
```
//min/max number in an array
var numbers = [5, 6, 7, 8, 9];

//var max = Math.min.apply(null, numbers);
```
f.bind(null, obj);
To make a function that is called with a particular 'this' value. 

Example:
```
this.x = 9;
var module = {
  x: 81,
  getX: function() {return this.x;}
};
module.getX();
var retrieveX = module.getX;
retrieveX(); // returns 9 - the function gets invoked at the global scope;
var boundGetX = retriveX.bind(module);
boundGetX(); // 81
```
More usage please refer to Mozilla.
