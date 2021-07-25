# Result.Net
to get started using the library you can install it from the [NuGet](https://www.nuget.org/packages/YoussefSell.Result.Net/) package manager `Install-Package YoussefSell.Result.Net`
  
Result.Net is a library that exposes a Result object that allows you to encapsulate the execution status of an operation so that instead of throwing exceptions you return a result object that describes the status of the execution, this is a common pattern you may want to read this article "[To Throw or To Return (Exceptions vs Result Object)?](https://youssefsellami.com/exceptions_vs_result_object)" for more details on when to use the Result Object pattern over exception and when not.
  
the library gives you three types of the Result objects:
1. **Result**: this type is used to describe the execution status of a void method with no return value.
2. **Result<>**: this type is a generic type that drives from Result, and is used to describe the execution status of a method with a return value.
3. **ListResult<>**: same as `Result<TData>` but it used if the generic type is a list, so that instead of using `Result<IEnumerable<float>>` we use `ListResult<float>`, which is internal driving from `Result<IReadOnlyCollection<TData>>`.
  
for more details on each Result object type, check out the [Result Object Page](https://github.com/YoussefSell/Result.Net/wiki/Result-Object).
  
when you will use the Result object you are not going to instantiate the object directly using the new keyword (which you can by the way), but you will utilize one of the static methods on the Result type to create your instance.
  
to create a successful result use `Result.Success()`, and to create a failure result use `Result.Failure()`.  
for more details on the available method check the [helper methods page](https://github.com/YoussefSell/Result.Net/wiki/Helper-methods).


