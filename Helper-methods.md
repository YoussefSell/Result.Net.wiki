you will find several helper functions both static and extension methods that will help you create your result object instance in a chaining manner.

### 1- Static Methods:
a list of static methods that you can use to create a Result Object instance with both Success and failed status.
  
**- Result.Success()**  
a static method on the Result class this function is your entry to create a Result instance with a Success status.
```csharp
// create success result instance
Result successResult = Result.Success();
```
  
**- Result.Success<>()**  
a generic overload on the `Result.Success()` method to create a `Result<TData>` instance with a Success status and a value.
```csharp
// create success result instance with a float value
Result<float> successResult = Result.Success<float>(1.1);
```
  
**- Result.ListSuccess<>()**  
a static method to create a Result object for a list with a success status
```csharp
// create success result instance for a list result
ListResult<float> successResult = Result.ListSuccess<float>(new float[] { 1.1, 2.2, 3.3 });
```
  
**- Result.Failure()**  
a static method on the Result class this function is your entry to create a Result instance with a Failed status.
```csharp
// create failure result instance
Result failureResult = Result.Failure();
```
  
**- Result.Failure<>()**  
a generic overload on the `Result.Failure()` method to create a `Result<TData>` instance with a Failed status and a value.
```csharp
// create failure result instance with a float value
Result<float> failureResult = Result.Failure<float>();
```
  
**- Result.ListFailure<>()**  
a static method to create a Result object for a list with a Failed status
```csharp
// create failure result instance for a list result
ListResult<float> failureResult = Result.ListFailure<float>();
```
### 2- Extension method:
a list of extension methods that you can use to customize the Result object instance.

**- .WithMessage()**  
use this function to add a message to the Result Obejct.
```csharp
// create failure result and a message to it
var result = Result.Failure()
     .WithMessage("failed to process the email");
```
  
**- .WithCode()**  
use this function to add a error code to the Result Obejct.
```csharp
// create failure result and a message to it
var result = Result.Failure()
     .WithCode("validation_failed");
```
  
**- .WithLogTraceCode()**  
use this function to add a log trace code to the Result Obejct.
```csharp
// create failure result and a message to it
var result = Result.Failure()
     .WithLogTraceCode("1TrEcZIDd938DsJZ948");
```