# Empty collections

## Empty Enumerable

An `EmptyEnumerable<T>` is an enumerable which doesn't contain any elements. This class has no state and is implemented as a singleton. The single instance can be accessed via the `Instance` property.

The `GetEnumerator` method returns an `EmptyEnumerator<T>`.

Examples of usage are available [here](https://github.com/TolikPylypchuk/CSX/blob/master/CSX.Tests/Collections/EmptyEnumerableTests.cs).

## Empty Enumerator

An empty enumerator of type `T` is represented by the class `EmptyEnumerator<T>`. This class has no state and is implemented as a singleton. The single instance can be accessed via the `Instance` property.

`MoveNext()` does nothing and always returns false. `Reset()` and `Dispose()` also do nothing.

`Current` throws an `InvalidOperationException`. This property should never be called as per the specification of enumerators (because `MoveNext()` returns false).

Examples of usage are available [here](https://github.com/TolikPylypchuk/CSX/blob/master/CSX.Tests/Collections/EmptyEnumeratorTests.cs).
