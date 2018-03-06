## Test Naming convetion

In ADF we choose to write  Behavior Driven Development (BDD) — Tests are written in a non-technical language that everyone can understand. 
Following names are examples on how you should title a test:

* Should_ExpectedBehavior_When_StateUnderTest
* Should_ThrowException_When_ConditionIsSatisfied
* Should_NotShowButton_IfUserIsGuest

## Isolated unit tests and TestBed

* You should write isolated unit tests for pipes and services.
* You should use the Angular testing utilities include the TestBed class and several helper functions from @angular/core/testing for  components 



## Resources

* [Angular test guide](https://angular.io/guide/testing)
