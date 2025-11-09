Kraken Static Typing Advice
===========================

This is a set of documentation about writing strongly typed Python, specifically
within a large Django monolith.

It comes from work undertaken to add stronger types to the multi million line
Django Monolith that powers https://kraken.tech.

It was primarily written by Stephen Moore (`@delfick`_) with a lot of editing
assistance from Javier Candeira (`@candeira`_) and Grace Young (`@gracey-dev`_).

.. _@delfick: https://github.com/delfick

.. _@candeira: https://github.com/candeira

.. _@gracey-dev: https://github.com/gracey-dev

.. toctree::
   :maxdepth: 1

   advice/understanding_annotations
   advice/understanding_typevars
   advice/strongly_typed_decorators_and_descriptors
   advice/using_abc_vs_protocols
   advice/types_for_args_and_kwargs
   advice/django_querysets
   advice/type_annotations_for_django_views
   advice/type_annotations_for_django_forms
   advice/type_annotations_for_django_commands
