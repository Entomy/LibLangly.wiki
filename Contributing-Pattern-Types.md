At this point **Patterns** is pretty featureful and will handle the majority of patterns one will need. However, there is still a need to define the approach to taken when defining a new pattern. This is especially true when defining pattern types that exist purely as an internal optimization.

First consider whether this pattern introduces new behavior, that is, the ability to define a new pattern, or is analogous to existing patterns and is meant to replace sections of a pattern through graph rewriting. This will effect how the contribution will be made. In either instance the general approach is the same.

 * **Do** implement an `internal sealed class` which inherits from a `Pattern` class and implements `IEquatable<>` of itself.
   * A `Pattern` class is an `abstract` class which itself derives from `Pattern`. Examples include `Literal` and `Combinator`. Use the most specialized `Pattern` class possible.
   * **Reduce** to `internal class` only if introducing another pattern type that will inherit from this type, such as what was done with `Ranger`.
 * **Do** implement `CheckHeader()` and `Consume()`.
   * **If** the type is Negatable, **Do** implement `Neglect()`, **Else** have `Neglect()` throw `NotImplementedException`.
 * **Do** implement `Equals(Object)` and `IEquatable<T>.Equals()` for your type.
   * **Also** override `Equals(String)` and `Equals(ReadOnlySpan<Char>)`, **But** only if they require unique logic. Most won't.
 * **If** the type is a new pattern behavior, **Do** add a construction method to Bindings.
   * **Then** add a native F# function.
 * **If** the type is a pattern optimization, **Do** overload or otherwise add logic to create your new type in place of what the default would be.
 * **If** the type is a pattern optimization, **Do** ensure that an existing test covers this behavior.
   * **If** no existing test will rewrite into this new type, create a new test class with an instance where this will occur.
 * **Do** create a new test class for your type, and test both `Consume()` and `Equals(String)` if overridden.
   * **If** your type is Negatable, **Do** add a test in `NegatorTests` for it.
 * **Do** implement a benchmark for your types `Consume()` in its own Benchmark class, and add this class to the selection logic in Program.
 * **Do** run the tests and benchmarks.