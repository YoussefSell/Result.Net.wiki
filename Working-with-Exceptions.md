the library exposes several functions to help you work with exceptions in a simple manner.  

### 1- Converting exceptions to result objects: 
to convert an exception to Result Object you can use `ToResult()` function.
```csharp
public Result DoSomeWork()
{
  try
  {
    // you code goes here
    return Result.Success();
  }
  catch(Exception ex)
  {
    return ex.ToResult();
  }
}
```
you can check the code of the function to see what it does to convert the exception to a result object [`ToResult()`]( https://github.com/YoussefSell/Result.Net/blob/4eb700d709c0e0c390e3fcbb6ebe93ab883d3f86/src/Result.Net/Result.Extensions.cs#L165)  
if you want to add the exception as an error to an existing resut object you can use `WithErrors()`
```csharp
public Result DoSomeWork()
{
  try
  {
    // you code goes here
    return Result.Success();
  }
  catch(Exception ex)
  {
    return Result.Failure()
      .WithError(ex);
  }
}
```
### 2- Converting Result objects to an exception:
to convert a result object to an exception you use this function `ToException()`, the return type of this function is a custom exception type which is `ResultException` this type inherits from Exception and add few props on top of it.
```csharp
public class ResultException : Exception {

    /// <summary>
    /// the error code associated with this result exception
    /// </summary>
    public string Code { get; set; }

    /// <summary>
    /// this list of errors associated with the result exception.
    /// </summary>
    public ICollection<ResultError> Errors { get; }

    /// <summary>
    /// a unique log trace code used to trace the result in logs
    /// </summary>
    public string LogTraceCode { get; }
}

```
the full class code can be found [here](https://github.com/YoussefSell/Result.Net/blob/main/src/Result.Net/Models/ResultException.cs)
```csharp
var resut = SomeOperation();

// if the operation has failed we will convert the result to exception
if (result.IsFailure()) {
    ResultException ex = result.ToException();
    
    /**
    to convert and throw 
    result.ToException().throw();
    */
}

```
now let say that you want to convert the result object to a custom exception type base on the result object failure, utilizing the Code property we can do that very easily. we just need to register a mapping between the Code and our exception using `ResultExceptionMapper` here is an example:
```csharp
// let assume that we need to throw an exception of type InvalidEmailHostException 
// when the operation failed because the email has an invalid host.

// define the exception -> code mapping
ResultExceptionMapper.AddMapping("invalid_email_host", result => {
     // you can use this action to init an instance of your exception
     return new InvalidEmailHostException(result);
});

// get the result of the operation
var result = someOperation(email);

// check if the result has failed because the email has an invalid host
if (result.FailedBecause("invalid_email_host")) {
    InvalidEmailHostException exception = (InvalidEmailHostException)result.ToException();
    // your code ...

    /**
    to cast the exception using AS<>();
    var exception = result.ToException()
         .As<InvalidEmailHostException>();

    to convert and throw 
    result.ToException().throw();
    */
}
```
as we have seen the function `ToException()` return the type `ResultException` so your custom exception must inherit from this type
```csharp
public class InvalidEmailHostException : ResultException {
    // your code ...
}
```


