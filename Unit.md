`Unit` is an empty struct. It is used where you need to return a value, but [there is no meaningful value to return](http://stackoverflow.com/questions/11318973/void-in-c-sharp-generics).

Instead of defining two versions of every library type, we just have `Unit` type which can be returned. Unit is usually accessed via `F.unit`.
