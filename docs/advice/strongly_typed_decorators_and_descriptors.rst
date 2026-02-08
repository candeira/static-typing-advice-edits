.. _strongly_typed_decorators_and_descriptors:

Strongly typed decorators/descriptors
=====================================

Python has an idiom we call a "decorator". The syntax for decorators uses the
``@`` symbol to "decorate" an object and giving it a side effect, changing its
signature/behaviour if it's a callable, or both.

Essentially, doing this:

.. code-block:: python

    @my_decorator
    def my_function() -> None:
        pass

Is equivalent to doing this:

.. code-block:: python

    def my_function() -> None:
        pass

    my_function = my_decorator(my_function)

In typing terms: the type of a decorated function or class is the return type
*of the decorator*.

Creating a strongly typed decorator means returning a callable value without
any implicit (or explicit!) ``Any`` types.

For example:

.. code-block:: python

    def my_decorator(func: Callable) -> Callable: ...

Is implicitly:

.. code-block:: python

    def my_decorator(func: Callable[..., Any]) -> Callable[..., Any]: ...

This is meaningless in typing terms! Decorators can live in different modules
from your function, which makes it very easy to erase the signature of a
function without even realising!

This document explains the various things we can do with decorators to make sure
they represent useful types.

A decorator that doesn't look at or transform the type it receives
------------------------------------------------------------------

This is the simplest form of decorator:

.. code-block:: python

    from collections.abc import Callable

    def register[T_Obj](obj: T_Obj) -> T_Obj:
        # Do something with the object
        return obj

Here we are using `PEP695 <https://peps.python.org/pep-0695/>`_ syntax to create
a ``typing.TypeVar`` called ``T_Obj`` and we say that whatever type we receive
is the type we return.

We can specify the expected attributes/methods of this object by declaring what
the TypeVar is bound to.

For example, if we want to say that this decorator can only be used on class
types that implement a ``process()`` method:

.. code-block:: python

    from typing import Protocol

    class HasProcessMethod(Protocol):
        def process(self) -> bool: ...
    
    def register[T_Obj: HasProcessMethod](obj: type[T_Obj]) -> type[T_Obj]:
        some_registry_not_in_example.add(obj.__name__, obj)
        return obj
        
    @register
    class Processor:
        def process(self) -> bool:
            return True

A decorator that doesn't look at or transform the signature but does add to what the function does
--------------------------------------------------------------------------------------------------

This is another simple form of decorator. 

It's a bit more complex because now we need to transfer the type of the signature
to the new function created and returned by the decorator:

.. code-block:: python

    from collections.abc import Callable

    def register[**P_Args, T_Ret](
        func: Callable[P_Args, T_Ret]
    ) -> Callable[P_Args, T_Ret]:
        @functools.wraps(func)
        def wrapped(*args: P_Args.args, **kwargs: P_Args.kwargs) -> T_Ret:
            print("Doing stuff!")
            return func(*args, **kwargs)
        return wrapped

Here we are using `PEP695 <https://peps.python.org/pep-0695/>`_ syntax to create
a ``typing.ParamSpec`` called ``P_Args`` and a ``typing.TypeVar`` called ``T_Ret`` 
and then we create a new function that expects the same arguments as the function
we are wrapping and returns the same type. We then add a print statement and
execute the function as if we hadn't intercepted it.

.. note::

  📓 `functools.wraps <https://docs.python.org/3/library/functools.html#functools.wraps>`_
  is a very handy decorator from the standard library; it changes the function
  such that at runtime it looks like the function we are wrapping.

Note that, with this kind of decorator, we lose anything about the type of the
object that isn't part of it being callable because we are returning something
that only implements the calling signature.

So for example

.. code-block:: python

    class SomeObj:
        def __call__(self) -> int:
            return 2
            
    instance = register(SomeObj())
    # instance is a function, not an instance of SomeObj!

In practice this can rarely be a problem, but it's still something to keep in
mind!

A decorator that takes in arguments
-----------------------------------

A decorator that takes in arguments is effectively a function that itself
returns a decorator, which then takes in a function and returns the decorated
function.

So to be explicit about what ``@`` does in this case, this is a minimal case:

.. code-block:: python

    @register(name="stuff")
    class Blah:
        pass

Is:

.. code-block:: python

    def Blah:
        pass
        
    Blah = register(name="stuff")(Blah)

Or to break it in a different way

.. code-block:: python

    register_as_stuff = register(name="stuff")

    @register_as_stuff
    class Blah:
        pass

So we want a callable that returns a callable which itself takes a callable
and returns a callable!

An easy way to do this is to create a class constructor that returns an object
with a ``__call__`` method:

.. code-block:: python

    class register:
        def __init__(self, name: str | None = None) -> None:
            self.name = name
        
        def __call__[T_Obj](self, obj: type[T_Obj]) -> type[T_Obj]:
            name = obj.__name__
            if self.name is not None:
                name = self.name
                
            some_registry_not_in_example.add(name, obj)
            return obj

Or if we're specifically wrapping a function:

.. code-block:: python

    from collections.abc import Callable

    class log_on_call:
        def __init__(self, message: str = "Called!") -> None:
            self.message = message
        
        def __call__[**P_Args, T_Ret](
            self, func: Callable[P_Args, T_Ret]
        ) -> Callable[P_Args, T_Ret]:
            @functools.wraps(func)
            def wrapped(*args: P_Args.args, **kwargs: P_Args.kwargs) -> T_Ret:
                print(self.message)
                return func(*args, **kwargs)
            
            return wrapped

The readers who pick things up quickly will notice that a decorator
that doesn't take arguments can also be specified as a class!

.. code-block:: python

    class log_on_call[**P_Args, T_Ret]:
        def __init__(self, func: Callable[P_Args, T_Ret]) -> None:
            self.func = func
            
        def __call__(self, *args: P_Args.args, **kwargs: P_Args.kwargs) -> T_Ret:
            print("Called!")
            return self.func(*args, **kwargs)

Using contextlib.contextmanager
-------------------------------

When the decorator takes in an argument and doesn't need to look at or change
the arguments passed into the function, a very easy way of creating a decorator
is using `contextlib.contextmanager <https://docs.python.org/3/library/contextlib.html#contextlib.contextmanager>`_.

For example, the ``log_on_call`` example in the previous section can also be
written as:

.. code-block:: python

    import contextlib
    from collections.abc import Iterator

    @contextlib.contextmanager
    def log_on_call(message: str = "Called") -> Iterator[None]:
        print(message)
        yield
        
    @log_on_call("hello")
    def my_function() -> int:
        return 3

The ``contextlib.contextmanager`` decorator will return an object that implements
both a decorator (using ``__call__``) and a context manager
(using ``__enter__`` and ``__exit__``).

A decorator that wants a specific signature (excluding methods)
---------------------------------------------------------------

When we want a decorator to care about how the function's input is typed we need
to declare that input type explicitly!

For example:

.. code-block:: python

    from typing import Protocol
    import functools

    class Counter(Protocol):
        def __call__(self, numbers: list[int]) -> int: ...
        
    def ensure_got_is_not_empty(func: Counter) -> Counter:
        @functools.wraps(func)
        def wrapped(numbers: list[int]) -> int:
            if not numbers:
                # demonstrating a point, not making good code!
                numbers = [4, 5, 6]
                
            return func(numbers)
        return wrapped
        
    @ensure_got_is_not_empty
    def count_length(numbers: list[int]) -> int:
        return len(numbers)

Eagle-eyed readers may notice a problem here: What if we want to do this?:

.. code-block:: python

    @ensure_got_is_not_empty
    def count_length(got: list[int], *, count_double: bool = True) -> int:
        count = len(got)
        if count_double:
            count *= 2
        return count

    # TypeError: count_length() got an unexpected keyword argument 'count_double'
    # a.py:30: error: Unexpected keyword argument "count_double" for "__call__" of "Counter"  [call-arg]
    count_length([1, 2, 3], count_double=False)

In this scenario, we make a callable protocol that is itself generic to the
rest of the signature:

.. code-block:: python

    from typing import Protocol
    import functools

    class TakesList[**P_Args, T_Ret: int](Protocol):
        def __call__(
            self, got: list[int], *args: P_Args.args, **kwargs: P_Args.kwargs
        ) -> T_Ret: ...

    def ensure_got_is_not_empty[**P_Args, T_Ret: int](
        func: TakesList[P_Args, T_Ret],
    ) -> TakesList[P_Args, T_Ret]:
        @functools.wraps(func)
        def wrapped(got: list[int], *args: P_Args.args, **kwargs: P_Args.kwargs) -> T_Ret:
            if not got:
                # demonstrating a point, not making good code!
                got = [4, 5, 6]

            return func(got, *args, **kwargs)

        return wrapped

    @ensure_got_is_not_empty
    def count_length(got: list[int], *, count_double: bool = True) -> int:
        count = len(got)
        if count_double:
            count *= 2
        return count

    print(count_length([1, 2, 3], count_double=False))
    # prints: 3

    print(count_length([1, 2, 3]))
    # prints: 6

    print(count_length([]))
    # prints: 6

Note, however, that the implementation above wouldn't work on a method like this
one:

.. code-block:: python

    class Thing:
        # a.py:44: note: "TakesList[Never, Never].__call__" has type 
        # "Callable[[Arg(list[int], 'got'), VarArg(Never), KwArg(Never)], Never]"
        @ensure_got_is_not_empty
        def count_length(self, got: list[int]) -> int:
            return len(got)

We can also make decorators that look into the inputs of the callable they're
wrapping and which will work on methods. For this purpose we need to create a
custom descriptor.

How methods work
----------------

In python, accessing a method on a class returns a function. Accessing the same
method on an instance of that class returns a ``types.MethodType`` object.

The difference is that the function on the class has one more parameter than
the method!

Let's demonstrate:

.. code-block:: python

    class Thing:
        def method(self, one: int) -> int:
            return 1
            
            
    import inspect

    print(inspect.signature(Thing.method))
    # prints: (self, one: int) -> int

    print(inspect.signature(Thing().method))
    # prints: (one: int) -> int

A simple way of thinking about this is that an instance method passes in the
``self`` argument for you when you call it on an object instance.

Or in more academic words, an instance method is a function that's already
partially applied on its first parameter ``self``, which is the instance that
the method was accessed on.

The way Python does this is by turning any function into a
"`descriptor <https://docs.python.org/3/howto/descriptor.html>`_" object at
class creation time.

A Python descriptor is an object that implements ``__get__`` and optionally one
or more of ``__set__`` , ``__delete__``  and ``__set_name__``. For the purposes
of this explanation we only care about ``__get__``

Let's demonstrate the behaviour with an example:

.. code-block:: python

    from typing import Self, overload

    class MyDescriptor:
        # We use the @overload to tell mypy that when instance is None
        # the dunder get will return an instance of the descriptor
        @overload
        def __get__(self, instance: None, owner: type) -> Self: ...
        
        # And that if we get an object for instance then we return an integer
        @overload
        def __get__(self, instance: object, owner: type) -> int: ...
        
        # And then we provide the implementation for dunder get
        def __get__(self, instance: object | None, owner: type) -> Self | int:
            if instance is None:
                return self

            return 4

    class Thing:
        num = MyDescriptor()

    print(Thing.num)
    # prints: <__main__.MyDescriptor object at 0x102d9bdd0>

    thing_instance = Thing()
    print(thing_instance.num)
    # prints: 4

These are our two scenarios:

- when accessing the attribute on the ``Thing`` **class object**, Python sees that
  the object implements ``__get__``, and it calls ``__get__(None, Thing)``;
  our implementation returns the descriptor instance.
- when accessing the attribute on a ``Thing()`` **instance**, Python will call
  ``__get__(thing_instance, Thing)`` and the implementation will return an
  integer.

We can see the way that Python turns functions into method objects on instances:

.. code-block:: python

    class Thing:
        def method(self, one: int) -> int:
            return one

    print(Thing.method)
    # prints: <function Thing.method at 0x102d6dc60>

    print(Thing().method)
    # prints: <bound method Thing.method of <__main__.Thing object at 0x102d878f0>>

    print(Thing().method.__func__)
    # prints: <function Thing.method at 0x102d6dc60>

We can effectively replicate the "bound method" object that Python creates by
thinking of it like the following simplified example:

.. code-block:: python

    import types

    # This is not a strongly typed descriptor
    class Method:
        # Deliberately not specifying a strong type for brevity
        def __init__(self, func: Callable) -> None:
            self.__func__ = func
            
            def __get__(
                self, instance: object | None, owner: type
            ) -> Callable:
                if instance is None:
                    # Accessing attribute on the class, return the original function
                    return self.__func__
                
                # Accessing attribute on an instance, return a method object
                # This is similar to saying functools.partial(self.func, instance)
                return types.MethodType(self.__func__, instance)

If you take a break from this very dense document for a bit you may already have
enough information to know how to make a descriptor that applies the decorator
from the previous section (Don't worry if you don't, it took the author of this
document a while to understand it too! It's straightforward but far from obvious)

Making a descriptor for applying a function decorator to a method
-----------------------------------------------------------------

.. note::

  😅 disclaimer: This is a technique that should be rare as it's only really
  necessary when you are interacting with the inputs to the decorated method
  from within the decorator.

This section makes a lot more sense after reading the previous section, so read
that first if you're jumping around in this document.

Let's say we have a decorator that expects a specific signature. This decorator
works for functions; now we want it to work for methods, so we'll make a separate
descriptor that wraps the method object for us.

Let's start with the decorator from two sections back:

.. code-block:: python

    from typing import Protocol
    import functools

    class TakesList[**P_Args, T_Ret: int](Protocol):
        def __call__(
            self, got: list[int], *args: P_Args.args, **kwargs: P_Args.kwargs
        ) -> T_Ret: ...

    def ensure_numbers_is_not_empty[**P_Args, T_Ret: int](
        func: TakesList[P_Args, T_Ret],
    ) -> TakesList[P_Args, T_Ret]:
        @functools.wraps(func)
        def wrapped(got: list[int], *args: P_Args.args, **kwargs: P_Args.kwargs) -> T_Ret:
            if not got:
                # demonstrating a point, not making good code!
                got = [4, 5, 6]

            return func(got, *args, **kwargs)

        return wrapped

We want to make a descriptor that takes a function with a leading ``self``
argument, and returns a function with the same signature, except for ``self``.

.. code-block:: python

    from typing import Protocol, Self, overload
    import types

    class TakesListClassFunction[T_Obj, **P_Args, T_Ret: int](Protocol):
        def __call__(
            self,
            instance: T_Obj,
            /,
            got: list[int],
            *args: P_Args.args,
            **kwargs: P_Args.kwargs,
        ) -> T_Ret: ...

    class ensure_got_is_not_empty_method[T_Obj, **P_Args, T_Ret: int]:
        def __init__(self, func: TakesListClassFunction[T_Obj, P_Args, T_Ret]) -> None:
            self.func = func

        # Tell type checker that we return instance of the descriptor 
        # when accessing attribute on the class
        @overload
        def __get__(self, instance: None, owner: type[T_Obj]) -> Self: ...

        # Tell type checker that we return our method 
        # when accessing attribute on the instance
        @overload
        def __get__(
            self, instance: T_Obj, owner: type[T_Obj]
        ) -> TakesList[P_Args, T_Ret]: ...

        def __get__(
            self, instance: T_Obj | None, owner: type[T_Obj]
        ) -> Self | TakesList[P_Args, T_Ret]:
            if instance is None:
                return self

            return ensure_got_is_not_empty(types.MethodType(self.func, instance))
            
            
    class Thing:
        @ensure_got_is_not_empty_method
        def count_length(self, /, got: list[int], *, count_double: bool = True) -> int:
            count = len(got)
            if count_double:
                count *= 2
            return count

    print(Thing().count_length([1, 2, 3], count_double=False))
    # prints: 3

    print(Thing().count_length([1, 2, 3]))
    # prints: 6

    print(Thing().count_length([]))
    # prints: 6

The previous example has two right answers:

- "Oh, I get it now!" <some of you, probably on your second or third pass>
- "What?!?!?" <most of you, at least on your first pass>

This is straightforward, just not obvious:

- ``TakesListClassFunction`` is a callable object that is generic to the type of
  the first argument, which we declare as positional only. The second argument,
  is either named ``numbers`` or passed in positionally. This callable is also
  generic to the rest of the signature and the type of the return
  (as long as it's a specialisation of ``int``).
- ``ensure_got_is_not_empty_method()`` is a descriptor that:
    - if accessed on the class method, returns itself, the instance of the
      descriptor.
    - if accessed on an instance, returns a callable matching our ``TakesList``
      protocol, which doesn't expect the additional instance argument.
- The implementation of ``ensure_got_is_not_empty_method`` will partially apply
  the ``Thing`` instance as the first argument to our function; this will make
  it satisfy the ``TakesList`` protocol. Our original ``ensure_got_is_not_empty``
  decorator is used to return a function where ``got`` is replaced with a non
  empty list if an empty value is passed in.
- The ``Thing.count_length`` method signature has a ``/`` after ``self`` so that
  mypy can understand the type of ``self`` and not complain with something about
  ``ensure_got_is_not_empty_method[Never, Never, Never]``

A method decorator that accesses the instance but otherwise doesn't care about the signature
--------------------------------------------------------------------------------------------

If the method decorator doesn't care about the method's signature except for the
passed-in instance, we have two options:

- a decorator implemented as a plain function,
- a descriptor.

Which one is appropriate depends on what you're actually doing and whether you
want to guarantee that the instance you are working with is the one that
originally accessed the attribute we are creating.

.. code-block:: python

    from collections.abc import Callable
    import functools
    import types
    from typing import Protocol, Concatenate, Self, overload, TYPE_CHECKING

    class CanBeValidated(Protocol):
        def validate(self) -> None: ...

    # As a decorator
    # Note: If this were implemented as a class then it wouldn't work,
    # because Python won't wrap a method type!
    def ensure_validated[T_Obj: CanBeValidated, **P_Args, T_Ret](
        func: Callable[Concatenate[T_Obj, P_Args], T_Ret],
    ) -> Callable[Concatenate[T_Obj, P_Args], T_Ret]:
        @functools.wraps(func)
        def wrapped(
            instance: T_Obj, /, *args: P_Args.args, **kwargs: P_Args.kwargs
        ) -> T_Ret:
            instance.validate()
            return func(instance, *args, **kwargs)

        return wrapped

    # As a descriptor
    class ensure_is_validated[T_Obj: CanBeValidated, **P_Args, T_Ret]:
        def __init__(self, func: Callable[Concatenate[T_Obj, P_Args], T_Ret]) -> None:
            self.func = func

        @overload
        def __get__(self, instance: None, owner: type[T_Obj]) -> Self: ...

        @overload
        def __get__(
            self, instance: T_Obj, owner: type[T_Obj]
        ) -> Callable[P_Args, T_Ret]: ...

        def __get__(
            self, instance: T_Obj | None, owner: type[T_Obj]
        ) -> Self | Callable[P_Args, T_Ret]:
            if instance is None:
                return self

            # If we want to access `instance` at the point the method is accessed, we do that here

            @functools.wraps(self.func)
            def wrapped(
                obj: T_Obj, /, *args: P_Args.args, **kwargs: P_Args.kwargs
            ) -> T_Ret:
                # If we want to guarantee the instance we are working with is
                # on the instance we accessed this attribute on on then we use
                # `instance` otherwise if we use the first argument passed into
                # the function (the `obj` variable) then other decorators may
                # mean that it's not actually the same as `instance`!
                instance.validate()
                return self.func(obj, *args, **kwargs)

            return types.MethodType(wrapped, instance)

    class Thing:
        def validate(self) -> None:
            raise Exception("Computer says no!")

        # With the decorator
        @ensure_validated
        def blah(self, one: int) -> bool:
            print(one)
            return True

        # With the descriptor
        @ensure_is_validated
        def stuff(self, two: str) -> None:
            print(two)

    if TYPE_CHECKING:
        reveal_type(Thing.blah)
        # example.py:76: note: Revealed type is "def (a.Thing, one: builtins.int) -> builtins.bool"

        reveal_type(Thing().blah)
        # example.py:79: note: Revealed type is "def (one: builtins.int) -> builtins.bool"

        reveal_type(Thing.stuff)
        # example.py:83: note: Revealed type is "a.ensure_is_validated[a.Thing, [two: builtins.str], None]"

        reveal_type(Thing().stuff)
        # example.py:85: note: Revealed type is "def (two: builtins.str)"

    print(Thing.blah)
    # prints: <function Thing.blah at 0x102d60fe0>

    print(Thing().blah)
    # prints: <bound method Thing.blah of <__main__.Thing object at 0x102bc8860>>

    print(Thing.stuff)
    # prints: <__main__.ensure_is_validated object at 0x102bc8380>

    print(Thing().stuff)
    # prints: <bound method Thing.stuff of <__main__.Thing object at 0x104e43650>>

    try:
        Thing().blah(1)
    except Exception as e:
        print(e)
        # prints: Computer says no!

    try:
        Thing().stuff("one")
    except Exception as e:
        print(e)
        # prints: Computer says no!
