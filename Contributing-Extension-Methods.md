**Extensions** holds extensions to `String` and `Char` as well as `IEnumerable<>` of `String` and `Char`. Each extension method is conceptually a self contained environment. This makes extensions easy. There are a few requirements however.

 * **Do** test your extension.
 * **Do** work on the most generic type possible.
   * In most cases this means something like `IEnumerable<String>` rather than `String[]`.
   * Specific type overloads are allowable if they allow a unique algorithm with high performance. This is almost never the case and will require an addition to **Benchmarks**.
 * **Do** fully document your additions. There is automatic documentation building that occurs, but you still need to add the actual documentation comments to the method.
 * **Do** provide F# functions that correspond with these extensions. These functions should have the following properties
   * Parameters should be curried, not tupled. Tupling may be allowable in certain instances where the semantics are justifiable, but tupled parameters are most likely a syntax mistake.
   * Parameter order should take pipelining into consideration. This can often mean inverting the order of the parameters from the extension method.
 * **Do not** introduce global variables.
 * **Do not** depend on global variables in other libraries.
 * **Do not** perform in place modification; there should be no side effects.

Remember, **Extensions** is an extension library, providing additional utility. While things should perform well, this is not a high performance library. Convoluted code for a marginal performance gain is not likely to be accepted.