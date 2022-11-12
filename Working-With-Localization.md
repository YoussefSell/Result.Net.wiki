the method `.WithMessage()` takes a string message as input and associates it with the Result object instance.  
so if you want to attach a localized message to the Result object, you need to do the following:
```
// so you may have an action that retrieves the localized message string
var localized_message =  GetLocalizedMessage("some_text_code");

// and then you pass the message value
var result = Result.Failure()
   .WithMessage(localized_message)
   .WithCode("some_error_code");
```
as you can see this breaks the fluent nature of the Result object instantiation.
now, how can we fix this?

## `.WithLocalizedMessage()`
in version 1.4.0 we have introduced a new extension method that will allow you to set the localized message in a more fluent manner.  
```
// to use the error code as the text_code
var result = Result.Failure()
   .WithCode("some_error_code")
   .WithLocalizedMessage();

// to use the error code as the text_code
var result = Result.Failure()
   .WithLocalizedMessage("text_code");
```
But where do these localized messages come from?

## ResultMessageLocalizer
we have introduced a new Static class to help you configure the options related to localization actions, this class exposes the following options:
#### `ResultMessageLocalizer.GetText`:
you need to set this property to a delegate that will return the appropriate localized string based on a given `text_code`
```
ResultMessageLocalizer.GetText = (text_code, _) => 
{
    // code to retrieve the localized messages, for example, form a resource manager or an in-memory Dictionary
    var localized_message = string.empty;

    return localized_message ;
}
```
#### `ResultMessageLocalizer.ThrowIfNotFound`:
a flag, if set to true an exception will be thrown in case the `GetText` method return no value (null or empty)
#### `ResultMessageLocalizer.ReturnNull`:
a flag, if set to true, null will be returned when no translation has been found for a given text_code, f not, the text_code value will be returned.
#### `ResultMessageLocalizer.Localize()`:
this method is what `WithLocalizedMessage()` calls internally to retrieve the messages, it holds the logic for validating the text_code and checking the return value of `GetText`.
```
// you can also use it to return the localized messages directly if you need them elsewhere
var localized_message = ResultMessageLocalizer.Localize("some_text_code");
```
## how to use `.WithLocalizedMessage()`
as we've seen in order to retrieve the localized message you need a `text_code`, here we have two options:  
1- using **error codes** as the text code:
```
var result = Result.Failure()
   .WithCode("some_error_code")
   .WithLocalizedMessage();
```
_Note: if you are using this option always make sure you are calling `WithCode()` before `WithLocalizedMessage()`_

2- using custom text code:
```
var result = Result.Failure()
   .WithLocalizedMessage("some_text_code");

var result = Result.Success()
   .WithLocalizedMessage("some_text_code");
```