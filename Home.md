Welcome to the CSX wiki!

CSX was written because I wanted to see how some functional constructs would look in C#. Spoiler: they aren't particularly pretty. I think it's mainly because of C# lack of type inference, curried functions and union types.

This library contains the following:

- Options
- Lists
- Results
- [Collections](https://github.com/TolikPylypchuk/CSX/wiki/Collections)
- [Functions](https://github.com/TolikPylypchuk/CSX/wiki/Functions)
- [Exceptions](https://github.com/TolikPylypchuk/CSX/wiki/Exceptions)

I chose to implement those structures using inheritance, with the base class being the structure, and subclasses its cases. I'm not sure it's the best way to do it, but it lets polymorphism deal with choosing the right cases thus eliminating a lot of boilerplate. And it's similar to Scala's sealed trait/final case classes pattern of defining union types.

Also, CSX is [super strcit](https://github.com/TolikPylypchuk/CSX/wiki/Handling-of-nulls-in-CSX) about `null` values.
