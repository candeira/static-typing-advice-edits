.. _django_commands:

Django Commands
===============

Django provides the ability to run "management commands" from the command line
as an alternative interface to the urlpatterns. 

The two methods on these classes relevant to this documentation are
``add_arguments`` and ``handle``  where the types of ``handle`` are determined
by what happens in ``add_arguments``.

For example:

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("--reason", required=True)

        def handle(self, *, reason: str, options: object) -> None:
            ...

When there are no arguments
---------------------------

When there are no additional arguments added to the parser, we can type the
handle method as follows:

.. code-block:: python

    from django.core.management import base

    class Command(base.BaseCommand):
        def handle(self, **options: object) -> None:
            ...

This is because we still do get keyword arguments from the arguments added to
the parser in the parent class. And these handle methods never* get positional
arguments and so we don't need to worry about ``*args: object`` when defining
these.

The only time arguments are passed into handle positionally
-----------------------------------------------------------

There is only one scenario where arguments are passed in positionally: if the
``add_argument`` is for ``args``.

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("args", nargs="*")

        def handle(self, *args: object, **options: object) -> None:
            ...

Positional arguments on the cli
-------------------------------

When arguments are added that aren't prefixed with a dash, they are positional on
the cli. For example:

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("reason")

        def handle(self, *, reason: str, **options: object) -> None:
            ...

.. code-block:: python

    python manage.py my_command -- "Because I want to"

Positional arguments are not optional and so when we annotated them in ``handle``
they can be assumed to always have a value. What type of value depends on other
arguments passed into ``add_argument``. Continue reading for more on that.

These arguments are passed into ``handle`` as keyword arguments as the name of
the argument. So if this was instead named ``stuff`` then we would expect to
receive the keyword argument ``stuff`` instead.

There is no ``dest`` or ``required`` option when we define a positional argument.

Flag'd arguments on the cli
---------------------------

When an argument is added that is prefixed with a dash, then they must be prefixed
with that flag on the cli and can appear in any order. For example:

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("--one")
            parser.add_argument("--two")

        def handle(self,
            *,
            one: str | None,
            two: str | None,
            **options: object,
        ) -> None:
            ...

.. code-block:: python

    python manage.py my_command --one "1" --two "2"
    python manage.py my_command --two "2" --one "1"

The name of the argument depends on the ``dest`` option if it is provided or the
flag itself.

For example:

.. code-block:: python

    add_argument("-f", "--file") # argument passed in as "file"

    add_argument("-i", "--incident-id") # argument passed in as "incident_id"

    add_argument("--file", dest="csv_file") # argument passed in as csv_file

By default, flag'd arguments are not mandatory and so if ``required=True`` is not
supplied then they should be annotated as optional.

.. note::

    ❗ do not give default values in handle, if there is a default value, that
    should be provided when calling add_argument

Note that if a flag is not provided on the cli and that flag does not have
``required=True``, it will still be passed in as a keyword argument, but it will
be passed in as None.

Default values
--------------

It is best to provide default values when we run ``add_argument`` rather than
in the signature for ``handle``.

For example, instead of writing this:

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("--one")

        def handle(
            self,
            *,
            # Don't provide default here
            one: str | None = "",
            **options: object
        ) -> None:
            ...

Do this instead:

.. code-block:: python

    from django.core.management import base


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("--one", default="")

        def handle(
            self,
            *,
            one: str,
            **options: object
        ) -> None:
            ...

Normalising the type (dates, files, ints, etc)
----------------------------------------------

We can make it so that the ``handle`` gets the arguments as particular types by
using the ``type`` keyword.

For example:

.. code-block:: python

    from django.core.management import base
    from typing import IO
    import datetime
    import argparse


    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument("--my-integer", type=int)

            parser.add_argument("--my-file", type=argparse.FileType("r"))

            parser.add_argument("--my-date", type=argparse.date)

            parser.add_argument("--my-date-time", type=argparse.date_time)

        def handle(
            self,
            *,
            my_integer: int | None,
            my_file: IO[str] | None,
            my_date: datetime.date | None,
            my_date_time: datetime.datetime | None,
            **options: object
        ) -> None:
            ...

Note that for dates we can ensure a default date, for example:

.. code-block:: python

    from django.core.management import base
    from typing import IO
    import datetime
    import argparse

    class Command(base.BaseCommand):
        def add_arguments(self, parser: base.CommandParser) -> None:
            parser.add_argument(
                "--my-date",
                type=argparse.date,
                default=datetime.datetime.today(),
            )

            parser.add_argument(
                "--my-date-time",
                type=argparse.date_time,
                default=datetime.datetime.now(),
            )

        def handle(
            self,
            *,
            my_date: datetime.date,
            my_date_time: datetime.datetime,
            **options: object
        ) -> None:
            ...
