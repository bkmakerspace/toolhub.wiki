These libraries are used throughout toolhub and are linked here for reference.

Versions are not linked here, consult the pyproject.toml for installed versions
# Python

## [Django](http://djangoproject.com)
The main web framework used in the project.

## [django-braces](https://django-braces.readthedocs.io/en/latest/)
Django Class Based Views mixins and helpers

## [django-tagulous](https://github.com/radiac/django-tagulous)
Model tagging and taxonomies

## [django-extensions](https://django-extensions.readthedocs.io)
Misc utilities, abstract models, commands to help with Django app development

## [django-markdownx](https://github.com/neutronX/django-markdownx/)
markdown preview and saving model fields

## [django-jinja-markdown](https://github.com/pmac/django-jinja-markdown)
Add support of parsing markdown formatted text and outputting it in Jinja templates.

## [django-colorful](https://github.com/charettes/django-colorful)
Color model fields, stored a hex color to be used in interfaces.

## jinja2 and [django-jinja](https://github.com/niwinz/django-jinja)
Jinja2 is a templating engine for python applications with many modern features. To learn about jinja2 syntax and semantics visit the template designer documentation:

http://jinja.pocoo.org/docs/2.10/templates/

We use the `django-jinja` package to help interface Django's existing template tags and filters with the Jinja2 environment. When developing or editing templates for toolhub it is very useful to be aware of what is available.

## [django-crispy-forms](https://github.com/django-crispy-forms/django-crispy-forms)
Helps generate forms with support for Bootstrap 4

## [django-filter](https://github.com/carltongibson/django-filter/)
Automated form generation for queryset filtering. Can be used in many places. Currently used to filter the tool list pages.

## [pycatalog](https://github.com/jsatt/python-catalog)
Flexible enums

## [transitions](https://github.com/pytransitions/transitions)
Finite state machine we use to handle tool borrowing state. Can be used to handle state on other models as well.
