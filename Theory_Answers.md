# Part 01: Theoretical Questions

## Q1

**a) Method overloading vs. method overriding**

| Overloading | Overriding |
|---|---|
| Same method name with different parameters | Same signature, new implementation in a child class |
| Usually in the same class (can also be in a child) | Requires inheritance |
| No special keywords | Parent uses `virtual` or `abstract`, child uses `override` |
| Resolved at compile time | Resolved at runtime |

Example: `UpdateWeight(decimal)` and `UpdateWeight(decimal, decimal)` are overloads. `PrintShipment()` in `ExpressShipment` is an override.

**b) Static vs. dynamic binding**

- **Static (early) binding:** the compiler decides which method to call, based on the declared type and arguments. It applies to overloaded and non-virtual methods.
- **Dynamic (late) binding:** the method is chosen at runtime, based on the actual object. It applies to virtual, abstract and overridden methods.

In `Shipment s = new ExpressShipment(...); s.PrintShipment();` the `ExpressShipment` version runs.

## Q2

**a)** `sealed` on a class prevents any other class from inheriting from it.

**b)** A sealed class cannot be inherited at all. A sealed method is an override that child classes cannot override again, while the class itself can still be inherited. In C#, `sealed` on a method is used with `override`.

**c)** No. `sealed` ends the override chain for that method, so trying to override it causes a compile-time error. A child can hide it with `new`, but that is not overriding.
