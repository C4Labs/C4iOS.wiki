# C4 Code Style Guide

## Access Control

* Use `private` sparingly. By default things are `internal`, so unless it's something that needs to be `public` just skip the access specifier. Use `private` only if the variable or function is an implementation detail.

## Optionals

* Never use `!` unless you are completely certain that the optional will never be nil. Instead use `if let` and `guard`

