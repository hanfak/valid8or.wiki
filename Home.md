Welcome to the valid8or wiki!

Here you can find the documentation and examples for this library.

## What is Valid8or

Valid8or is a lightweight java validation library.

### Features: 
* Readable interface
* Fluent builder style DSL, which guides the user to the correct options
* Create multiple and easy to read validation rules
* It uses predicate lambdas for rules, and specific exceptions with exception message for each validation rule, with access to the input. 
* Instead of stating a specific exception, you can just specify an exception message and default exception will be used.
* You can also add a consumer (ie a logger) to capture the information when the validation fails. 
* After validating, can return the input or an optional input
* Methods that check if input is valid or invalid, and a list of the validations that failed
* Set of simple predicates to use for validation rules
* (TODO) Validating using the notification pattern, where all validation rules that fail will have there exception message included in a default or custom exception

The aim of this library is to have a DSL that makes it easy to write complex validation rules, and if they fail an exception is thrown.

## The current implementation allows the user to:

Must Satisfy
* Apply multiple validation rules to some input. If **one** validation rule fails then it's corresponding exception will be thrown. If all rules passes then the input is valid
* (TODO) Notification pattern

Could Satisfy
* Apply multiple validation rules to some input. If **all** validation rule fails then it's corresponding exception will be thrown. If one validation rule passes then the the input is valid
* (TODO) Notification pattern


