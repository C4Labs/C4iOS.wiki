# C4 Code Style Guide

## Naming

* Use descriptive names with camel case. Class names should be capitalized, while method names and variables should start with a lower case letter.

## Spacing

* Indent using 4 spaces. Be sure to set this preference in Xcode.
* Opening braces go on the same line as the statement. Closing braces go on their own line except when followed by an `else`.
* There should be exactly one blank line between methods.

## Access Control

* Use `private` sparingly. By default things are `internal`, so unless it's something that needs to be `public` just skip the access specifier. Use `private` only if the variable or function is an implementation detail.

* Put the access control specifier first. For instance `public final class A` instead of `final public class A`.

* Put `public` first. For instance `public internal(set) var a` instead of `internal(set) public var a`.

## Optionals

* Never use `!` unless you are completely certain that the optional will never be nil. Instead use `if let` and `guard`
* Default to `guard` and provide a reason for failure:
```
guard let v = variable else {
    print("reason that the guard failed")
    return
}

v.doSomething()
```


## Closures

* Write closures without spaces around the `->`. For instance `()->()` instead of `() -> ()`.
* Use `()` instead of `Void`. For instance `()->()` instead of `Void->Void`.
* Call them actions, not closures. For instance `delay(time: Double, action: ()->())`.

## Other

For anything that was left out refer to the [GitHub Swift Style Guide](https://github.com/github/swift-style-guide)