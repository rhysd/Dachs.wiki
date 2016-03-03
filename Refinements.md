- Object construction
  - Class is a constant. Built-in `new` function take class as first argument and constructs the instance of it.
  - e.g. `new(User, "Linda", 28)` or using UFCS `User.new("Linda", 28)`
- All except for substitution are expression
  - `if` without `else` returns `()` (or `T?`)
- Generic class is a function constant which generates class constant
  - `class Point(I)` -> Function call `Point(Int)` returns class constant hence `Point(Int).new(1,2)` creates its instance.
  - `new` function also can take generic class as first argument and infers its template type parameters.  `new(Point, 1, 2)` is inferred to `new(Point(Int), 1, 2)`.
  