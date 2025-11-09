.. _django_forms:

Django Forms
============

This page is about adding strong types to Django form constructors.

About Django Forms
------------------

Django provides a validation/input framework called forms. The idea is that we
have a class that specifies what fields are expected and the shape of those
fields, and then we feed that class some information and we can use the object
to determine if our data is valid, and also get back a normalised view of that
data.

For example

.. code-block:: python

    from django import forms


    class CreateThing(forms.Form):
        name = forms.CharField()

        create_conversations = forms.BooleanField(
            label="With conversations?",
            required=False
        )


It is very normal in Django projects for forms to be used in subclasses of
:ref:`django.views.generic.FormView <types_for_formview>`.

In the default implementation of that class, the form will be instantiated on
every request with the result of the ``get_form_kwargs`` method, which by default
will have these two properties:

.. code-block:: python

    {"initial": self.get_initial(), "prefix": self.prefix()}

With these two additional attributes for POST and PUT requests

.. code-block:: python

    {"data": self.request.POST, "files": self.request.FILES}

Additional information when constructing a form
-----------------------------------------------

For views that inherit from ``generic.FormView``, we can pass from the view to the
form additional information using the ``get_form_kwargs`` method:

.. code-block:: python

    from octoenergy.interfaces.my_domain import forms
    from django.views import generic

    class MyView(generic.FormView):
        form_class = forms.MyAmazingForm

        def get_form_kwargs(self) -> dict[str, object]:
            kwargs = super().get_form_kwargs()
            kwargs["some_extra_info"] = 1
            return kwargs

And then we can add that extra information to the constructor of our form

.. code-block:: python

    from collections.abc import Iterable, Mapping, MutableMapping
    from typing import Any, NotRequired, TypedDict, Unpack

    from django import forms
    from django.core.files.uploadedfile import UploadedFile
    from django.forms.renderers import BaseRenderer
    from django.forms.utils import ErrorList
    from django.utils.datastructures import MultiValueDict


    class FormInitArgs(TypedDict):
        """
        It's useful to define this TypedDict in some common place
        """
        data: NotRequired[Mapping[str, Any] | None]
        files: NotRequired[MultiValueDict[str, UploadedFile] | None]
        auto_id: NotRequired[bool | str]
        prefix: NotRequired[str | None]
        initial: NotRequired[MutableMapping[str, Any] | None]
        error_class: NotRequired[type[ErrorList]]
        label_suffix: NotRequired[str | None]
        empty_permitted: NotRequired[bool]
        field_order: NotRequired[Iterable[str] | None]
        use_required_attribute: NotRequired[bool | None]
        renderer: NotRequired[BaseRenderer | None]


    class MyAmazingForm(forms.Form):
        def __init__(self,
            *,
            some_extra_info: int,
            **kwargs: Unpack[FormInitArgs],
        ) -> None:
            super().__init__(**kwargs)

.. note::

    📕 Using a TypedDict like this makes it easy to replicate the full signature
    without repeating 10 arguments that forms receive, however note that the
    implementation of Django forms allows these to be passed in positionally and
    so all uses of such forms need to be changed to pass in arguments as keywords.

    The default implementation of ``generic.FormView`` only ever
    constructs these forms with keyword arguments, so code within Django should
    never be passing in any of these arguments positionally.

And for ``forms.ModelForm``:

.. code-block:: python

    from collections.abc import Mapping, MutableMapping
    from typing import Any, NotRequired, TypedDict, Unpack

    from django import forms
    from django.core.files.uploadedfile import UploadedFile
    from django.db import models as django_models
    from django.forms.renderers import BaseRenderer
    from django.forms.utils import ErrorList
    from django.utils.datastructures import MultiValueDict
    from my_code import MyAmazingDjangoModel


    class ModelFormInitArgs[T_Model: django_models.Model](TypedDict):
        data: NotRequired[Mapping[str, Any] | None]
        files: NotRequired[MultiValueDict[str, UploadedFile] | None]
        auto_id: NotRequired[bool | str]
        prefix: NotRequired[str | None]
        initial: NotRequired[MutableMapping[str, Any] | None]
        error_class: NotRequired[type[ErrorList]]
        label_suffix: NotRequired[str | None]
        empty_permitted: NotRequired[bool]
        use_required_attribute: NotRequired[bool | None]
        renderer: NotRequired[BaseRenderer | None]
        instance: NotRequired[T_Model | None]


    class MyAmazingModelForm(forms.ModelForm[MyAmazingDjangoModel]):
        class Meta:
            model = MyAmazingDjangoModel

        def __init__(
            self,
            *,
            some_extra_info: int,
            **kwargs: Unpack[ModelFormInitArgs[MyAmazingDjangoModel]],
        ) -> None:
            super().__init__(**kwargs)

And for ``forms.BaseFormSet``

.. code-block:: python

    from collections.abc import Mapping, MutableMapping, Sequence
    from typing import Any, NotRequired, TypedDict, Unpack

    from django import forms
    from django.core.files.uploadedfile import UploadedFile
    from django.forms.utils import ErrorList
    from django.utils.datastructures import MultiValueDict


    class FormSetInitArgs(TypedDict):
        data: NotRequired[Mapping[str, Any] | None]
        files: NotRequired[MultiValueDict[str, UploadedFile] | None]
        auto_id: NotRequired[str]
        prefix: NotRequired[str | None]
        initial: NotRequired[Sequence[MutableMapping[str, Any]] | None]
        error_class: NotRequired[type[ErrorList]]
        form_kwargs: NotRequired[dict[str, object] | None]
        error_messages: NotRequired[Mapping[str, str] | None]


    class MyAmazingModelForm(forms.BaseFormSet):
        def __init__(
            self,
            *,
            some_extra_info: int,
            **kwargs: Unpack[FormSetInitArgs],
        ) -> None:
            super().__init__(**kwargs)

