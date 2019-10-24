The base library **Stringier** holds extensions to `String` and `Char`. Each extension method is conceptually a self contained environment. This makes extensions easy. There are a few requirements however.

 * **Do** test your extension.
 * **Do** work on the most generic type possible.
   * In most cases this means something like `IEnumerable<String>` rather than `String[]`.
   * Specific type overloads are allowable if they allow a unique algorithm with high performance. This is almost never the case and will require an addition to **Benchmarks**.
 * **Do** fully document your additions. There is automatic documentation building that occurs, but you still need to add the actual documentation comments to the method.
 * **Do not** introduce global variables.
 * **Do not** depend on global variables in other libraries.
 * **Do not** perform in place modification; there should be no side effects.
 * **If possible** use implementations that are viable for all targets. If this is not possible, implement a passing method for all targets, with selection using the `#if` and `#else` directives. If this is still not possible, ensure the entire method exists only for the targets in which it is viable.

Remember, **Stringier**, the base library, is an extension library, providing additional utility. While things should perform well, this is not a high performance library.