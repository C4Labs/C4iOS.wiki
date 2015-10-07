# Documenting Standards

This document describes the guidelines and specifications for documenting C4 code base. Anything that doesn't follow these guidelines will be rejected. Please read this carefully before contributing.

## Documenting style

The basic rule is "follow the current style". We want the documentation to follow the same formatting style throughout. In particular:

###### D1
Use the triple-slash markers `///` to mark documentation, rather than the block quote asterisk `/** */`.
```
///The example function does nothing, and takes no variables.
///
///func example() {
///}
```
###### D2
Code blocks should be wrapped with 4 ticks (above and below):

```
///````
///func example() {
///}
///````
```

###### D3
Always default to adding a code example. In general, a code example is necessary if the use of the function is ambiguous to a new user. Code examples are necessary for simple use cases.

For example, the `C4Log()` function requires some example code because it can have multiple kinds of input.
```
/// Prints a string to the console. Replacement for the noisy NSlog.
///
/// ````
/// C4Log("A message")
/// C4Log(0)
/// ````
/// - parameter string: A formatted string that will print to the console
```

However, the description of something like an `enum` does not require an example:

```
/// Rules for determining the region of a path that gets filled with color.
/// 
/// ````
/// public enum FillRule {
/// }
/// ````
```