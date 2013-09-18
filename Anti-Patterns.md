#### Related: [[Best Practices]]

2. Don't wrap `element` inside of `$()`. All AngularJS elements are already jq-objects
5. Don't do `if (!$scope.$$phase) $scope.$apply()`, it means your `$scope.$apply()` isn't high enough in the call stack.
6. Don't use jQuery to generate templates or DOM
7. Try to discover, fork and pull request existing plugins before starting new ones
8. If you find mistakes in the docs help out by submitting a patch