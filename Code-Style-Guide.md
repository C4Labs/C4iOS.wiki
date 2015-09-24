# C4 Code Style Guide

## Access Control

* Use `private` sparingly. By default things are `internal`, so unless it's something that needs to be `public` just skip the access specifier. Use `private` only if the variable or function is an implementation detail.

* Put the access control specifier first. For instance `public final class A` instead of `final public class A`.

* Put `public` first. For instance `public internal(set) var a` instead of `internal(set) public var a`.

## Optionals

* Never use `!` unless you are completely certain that the optional will never be nil. Instead use `if let` and `guard`


## Closures

* Write closures without spaces around the `->`. For instance `()->()` instead of `() -> ()`.
* Use `()` instead of `Void`. For instance `()->()` instead of `Void->Void`.
* Call them actions, not closures. For instance `delay(time: Double, action: ()->())`.
