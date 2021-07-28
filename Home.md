# Result.Net
to get started using the library you can install it from the [NuGet](https://www.nuget.org/packages/YoussefSell.Result.Net/) package manager `Install-Package YoussefSell.Result.Net`
  
Result.Net is a library that exposes a Result object that allows you to encapsulate the execution status of an operation so that instead of throwing exceptions you return a result object that describes the status of the execution, this is a common pattern you may want to read this article "[To Throw or To Return (Exceptions vs Result Object)?](https://youssefsellami.com/exceptions_vs_result_object)" for more details on when to use the Result Object pattern over exception and when not.
  
the library gives you three types of the Result objects:
1. **Result**: this type is used to describe the execution status of a void method with no return value.
2. **Result<>**: this type is a generic type that drives from Result, and is used to describe the execution status of a method with a return value.
3. **ListResult<>**: same as `Result<TData>` but it used if the generic type is a list, so that instead of using `Result<IEnumerable<float>>` we use `ListResult<float>`, which is internal driving from `Result<IReadOnlyCollection<TData>>`.
  
[Result Object Page](https://github.com/YoussefSell/Result.Net/wiki/Result-Object):  
check this page for more details on each Result object type.
  
[helper methods page](https://github.com/YoussefSell/Result.Net/wiki/Helper-methods):    
this page contains a detailed description of all methods that you can use to manipulate the Result Object.
  
[Working with Exceptions](https://github.com/YoussefSell/Result.Net/wiki/Working-with-Exceptions):  
On this page, you will learn how to combine exceptions with result objects. 

