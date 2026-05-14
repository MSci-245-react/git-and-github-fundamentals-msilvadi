# Lab 1 - Assignment 1

In Lecture 1, I learned that JavaScript has special values that represent the absence of data that being `null` and `undefined`. 
One surprising thing is that `typeof null` returns `"object"`, even though `null` is not an object.

what was tried in REPL:
```javascript
typeof null
```
REPL result:
```
'object'
```

## What I learned

- the type `null` means the value has been intentionally assigned to nothing whereas `undefined` means value has not been assigned yet.
- The result of `typeof null` is a bug because it returns `"object"`.
- Using `const` means the variable cannot be reassigned whereas `let` alllows for reassigning.
