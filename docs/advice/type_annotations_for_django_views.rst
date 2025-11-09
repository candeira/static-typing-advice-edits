.. _django_views:

Django Views
============

This page is about adding strong types to Django views (functions and classes).
It assumes the use of `Django Consistency Enforcer`_ which can be used to ensure
that the signatures on the views match the Django URLPatterns that the views
are referenced in.

.. _Django Consistency Enforcer: https://django-consistency-enforcer.readthedocs.io/en/latest/

.. note::

    🔥 A useful resource for understanding Django class based views can be found
    at https://ccbv.co.uk/

How Django Views work
---------------------

Django provides a concept of the view, which is a function that takes a request,
and returns a response:

.. code-block:: python

    from django import http


    def view(
        request: http.HttpRequest, *args: object, **kwargs: object
    ) -> http.HttpResponse:
        ...

These views are registered in what Django calls the ``urlconf``, which is
effectively a map of URLs to views:

.. code-block:: python

    from django.urls import path

    import my_views

    urlpatterns = [
        path("articles/2003/", my_views.get_articles),
        path("articles/<int:year>/", my_views.year_archive),
    ]

These URLs can contain named groups, which are passed into these views. For
example in our example above, the ``year_archive`` view will be called with the
``request`` object as well as a keyword argument named ``year`` of type ``int``.

Django provides some base classes that can be used to define these views:

.. code-block:: python

    from django.views import generic
    from django import http

    class MyView(generic.View):
        def get(
            self, request: http.HttpRequest, *args: object, **kwargs: object
        ) -> http.HttpResponse:
            return http.HttpResponse("yo")


    ...

    urlpatterns = [
        path("greeting", MyView.as_view())
    ]

This example demonstrates that to use one of these class based views, the result
of the classmethod ``as_view`` on such as class is used as a view.

Looking under the hood, we can see that the ``as_view`` classmethod effectively
returns:

.. code-block:: python

    def view(request, *args, **kwargs):
        instance = cls(**initkwargs)
        instance.setup(request, *args, **kwargs)
        if not hasattr(self, "request"):
            raise AttributeError(
                "%s instance has no 'request' attribute. Did you override "
                "setup() and forget to call super()?" % cls.__name__
            )
        return instance.dispatch(request, *args, **kwargs)

This documentation page explains some thoughts about how to add strong types to
these classes.

Types for ``generic.View`` (and all other views)
------------------------------------------------

It's very normal in Django for all class based views will inherit from
``generic.View`` (which can be enforced with `Django consistency enforcer`_). On
these classes, these are the "dispatch" methods:

.. code-block:: python

    from django import http
    from django.views import generic

    class View(generic.View):
        def setup(
            self, request: http.HttpRequest, *args: object, **kwargs: object
        ) -> None:
            super().setup(request, *args, *kwargs)

            # Ensure `super().setup` is called before doing anything else.
            # This happens directly before dispatch.
            # Calling `super().setup` ensures the view has `self.request` on it.

        def dispatch(
            self, request: http.HttpRequest, *args: object, **kwargs: object
        ) -> http.HttpResponse:

            # Do extra setup here, this happens before every request is processed.
            # Override this method instead of `setup` if you want to change the response.

            return super().dispatch(request, *args, **kwargs)

        # There are also methods for `head`, `post`, `options`, `delete`, `put`, 
        # and `patch` that match the signature of `dispatch` and `setup`.
        # These are called by the default implementation of dispatch, depending on
        # the HTTP method that was used to get to this view.
        # Override those, if there are specific HTTP methods that require different
        # logic.

Given setup and dispatch are only ever called by Django itself, and we tend to
not include views in more than one urlpattern, we can do a little better with
the ``kwargs`` into these methods and use explicit keyword arguments or a typed
dict.

For example, if the urlpattern looks like:

.. code-block:: python

    urlpatterns = [
        path("articles/<int:year>/", MyView.as_view()),
    ]

Then we can say:

.. code-block:: python

    from django.views import generic

    class MyView(generic.View):
        def setup(self, request: http.HttpRequest, *, year: int) -> None:
            super().setup(request, year=year)

Alternatively we can use `typing.Unpack`_ to give types to what is in the
keyword arguments **and name the TypedDict ``UrlArgs``**

.. _typing.Unpack: https://docs.python.org/3/library/typing.html#typing.Unpack

.. code-block:: python

    from typing import Unpack

    from django.views import generic


    class MyView(generic.View):
        class _UrlArgs(TypedDict):
            year: int

        def setup(
            self,
            request: http.HttpRequest,
            **kwargs: Unpack[_UrlArgs]
        ) -> None:
            super().setup(request, **kwargs)

            # Mypy knows `kwargs["year"]` is an integer.

The `Django consistency enforcer`_ library can also be used to enforce that
all url patterns have at least one named matching group if there are any matching
groups which means there will never have positional arguments after the ``request``
argument and ``*args: object`` may be omitted from these signatures.

Types for ``generic.TemplateView``
----------------------------------

This class adds the following methods that we care about:

.. note::

    ❗ Note these methods are only used by the default implementation of
    ``def get`` that ``TemplateView`` overrides

.. code-block:: python

    from django import http
    from django.views import generic

    class View(generic.TemplateView):
        # The default response_class, which is used by the default implementation
        # of render_to_response
        # default is django.template.response.TemplateResponse
        response_class: type[http.HttpResponse] = ...

        # If this is on the class, it is the default used by `get_template_names`
        template_name: str | None = None

        # The default implementation of `render_to_response` will use this as the
        # `using` argument when instantiating `response_class`
        template_engine: str | None = None

        # This is is passed into the `response_class` when it's being instantiated
        # when the `response_kwargs` does not already have a `content_type` key
        content_type: str | None

        def get_context_data(self, **kwargs: object) -> dict[str, object]:
            ctx = super().get_context_data(**kwargs)

            # Add extra information to `ctx` here. Try not to rely on what is in this object.
            # If you want something that is added into it by a parent class, then it's better
            # to have that information available separately in the parent class.

            # Also, override this method instead of defining a `extra_context` class
            # variable. As this way runtime logic and globally shared information
            # is avoided.

            # The `kwargs` passed into this function are the same `kwargs` that are passed
            # into the `view` function by Django when calling this view.

            return ctx

        def render_to_response(
            self, context: dict[str, object], **response_kwargs: object
        ) -> http.HttpResponse:
            # Override this if you want to add keyword arguments to instantiating `self.response_class`.
            # By default, no `response_kwargs` are provided to this function.

            # Unfortunately Django views are not typed very well, and so it would require an override
            # `# type: ignore` to change the signature of this function in your subclass.

            return super().render_to_response(context, **response_kwargs)

        def get_template_names(self) -> list[str]:
            # The default implementation of `render_to_response` will use the result of calling this method
            # as the `template` argument when instantiating `response_class`.

            return super().get_template_names()

Note that we shouldn't use the ``Unpack`` pattern for the ``kwargs`` in
``get_context_data`` because the inheritance chain makes static typing guarantees
difficult, unlike with ``setup`` and ``dispatch`` methods. This is why we should
not rely on what is inside those objects when we are overriding these methods to
add to the context provided.

Instead, in parent classes provide specific hooks for the different parts of
context that may be altered or removed in subclasses.

.. _types_for_formview:

Types for ``generic.FormView``
------------------------------

The ``generic.FormView`` class combines the implementation of ``render_to_response``
and ``get_template_names`` that is used by ``generic.TemplateView``
(but doesn't override the ``get`` method in the same way). It also adds this:

.. code-block:: python

    # One of the mixins used by FormView.
    class ProcessFormView(View):
        """Render a form on GET and processes it on POST."""

        def get(self, request, *args, **kwargs):
            """Handle GET requests: instantiate a blank version of the form."""
            return self.render_to_response(self.get_context_data())

        def post(self, request, *args, **kwargs):
            """
            Handle POST requests: instantiate a form instance with the passed
            POST variables and then check if it's valid.
            """
            form = self.get_form()
            if form.is_valid():
                return self.form_valid(form)
            else:
                return self.form_invalid(form)

        # PUT is a valid HTTP verb for creating (with a known URL) or editing an
        # object. Note that browsers only support POST for now.
        def put(self, *args, **kwargs):
            return self.post(*args, **kwargs)

As well as these methods:

.. code-block:: python

    from django import forms, http
    from django.views import generic


    class View[T_Form: forms.BaseForm](generic.FormView):
        """Provide a way to show and handle a form in a request."""

        # It's ok to override this instead of overriding `get_form_class`.
        form_class: type[T_Form] | None = None

        # Don't override this, instead override `get_initial`.
        initial: dict[str, object] = {}

        # It's preferable to override `get_prefix()` instead.
        prefix: str | None = None

        # It's preferable to instead override `get_success_url()`.
        success_url: str | None

        def get_initial(self) -> dict[str, object]:
            # The default implementation of `get_form_kwargs` will use the result of this for
            # its "initial" key.
            return super().get_initial()

        def get_prefix(self) -> str:
            # The default implementation of `get_form_kwargs` will use the result of this for
            # its "prefix" key.
            return super().get_prefix()

        def get_form_class(self) -> type[T_Form]:
            # Returns `self.form_class` by default.
            return super().get_form_class()

        def get_form(self, form_class: type[T_Form] = None) -> T_Form:
            # By default this will get the form class from `get_form_class` if no class
            # is provided, and then instantiate it with the result of `get_form_kwargs()`
            # as keyword arguments.
            return super().get_form(form_class)

        def get_form_kwargs(self) -> dict[str, object]:
            # This returns the keywords that are used to instantiate `form_class`.

            # By default it gets "initial" from `self.get_initial()`
            # and "prefix" from `self.get_prefix()`.

            # And when the HTTP method is POST or PUT
            # it gets "data" from `self.request.POST`
            # and "files" from `self.request.FILES`.

            kwargs = super().get_form_kwargs()

            # Add to this any extra arguments your form needs for instantiation.

            return kwargs

        def get_success_url(self) -> str:
            # This is the URL that is used to redirect to if the form is valid.

            # The default implementation will return `self.success_url`.
            return super().get_success_url()

        def form_valid(self, form: T_Form) -> http.HttpResponse:
            # This returns the result from the form being valid.
            # So if we are here, we know all the input was valid, we can
            # do further business logic validation here and any actions if
            # the completion of the form requires action.
            return super().form_valid()

        def form_invalid(self, form: T_Form) -> http.HttpResponse:
            # The default implementation of this will call
            # `return self.render_to_response(self.get_context_data(form=form))`.

            return super().form_invalid(form)

        def get_context_data(self, **kwargs: object) -> dict[str, object]:
            ctx = super().get_context_data(**kwargs)

            # This is the context for the template.
            # After calling super().get_context_data, this dictionary will always
            # have an instantiated form in it.
            # For a GET request, the form will be empty.
            # If we are responding to an invalid form, then the form will be
            # instantiated with that invalid data.

            return ctx

Types for ``generic.RedirectView``
----------------------------------

The ``generic.RedirectView`` class adds an additional method to those found in
``generic.View`` called ``get_redirect_url`` which takes the same arguments as the
other dispatch related methods but without the request object

So for example:

.. code-block:: python

    from django.views import generic


    class MyView(generic.RedirectView):
        def dispatch(
            self, request: http.HttpRequest, *, some_id: int    
        ) -> http.HttpResponse:
            return ...

        def get_redirect_url(self, *, some_id: int) -> str:
            return ...

Avoid mixins
------------

Inheritance is best used for specialisation rather than composition. And in the
case of Django views especially, which already have a complicated inheritance
structure, it is best to keep things simple and explicit.

It's good to extract common functionality and simplify how to achieve particular
tasks, but mixins tend to hide behaviour rather than simplify behaviour and this
makes it difficult to understand what a view is going to do without executing
code.

So instead of mixins, prefer helpers:

.. code-block:: python

    class MyView(generic.TemplateView):
        def setup(
            self, request: http.HttpRequest, *args: object, **kwargs: object
        ) -> http.HttpResponse:
            super().setup(request, *args, **kwargs)
            self.some_helper = MyAmazingHelper()

        def get_context_data(self, **kwargs: object) -> dict[str, object]:
            ctx = super().get_context_data(**kwargs)
            ctx.update(self.some_helper.make_context_data())
            return ctx

As in, the intention should remain in the view, but the helper is encapsulating
the how rather than hiding the what.

Authenticated users
-------------------

It's reasonable to add middleware that ensure that the ``request.user`` property
is an authenticated user.

In the codebase this documentation that spawned this documentation we found
that it's best to rely on ``self.request`` to get a type that knows what type
``request.user`` is:

.. code-block:: python

    from my_code import AuthenticatedUser
    from django import data


    class AuthenticatedRequest(http.HttpRequest):
        user: AuthenticatedUser


    class MyView:
        request: AuthenticatedRequest

The `Django consistency enforcer`_ library can be used to enforce that when this
annotation is provided, that it would be correct as it's ultimately only the
execution of the middleware that would hold this guarantee true.

Then on this class, methods are still annotated to take in ``http.HttpRequest``
and we rely on the first part of ``generic.View::setup`` being
``self.request = request`` to guarantee that we can always access ``self.request``
to get the request object and be sure that Mypy is correct in saying
``self.request.user`` is our specific ``AuthenticatedUser`` type.
