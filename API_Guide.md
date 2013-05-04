The purpose of this document is to define guidelines for designing the API of vispy.

In case of doubt, follow PEP8.

### Docstrings

Each public element (methods, classes, properties) of the API should be documented, so that we can use Sphinx to automatically generate the API documentation. We shall follow numpy's docstring convention.

Each module should have a docstring that briefly describes its purpose.

Private methods/classes should be documented too (if necessary) to help fellow coders.


### Naming conventions

  * methods use underscores: do_something()
  * attributes and properties as well.
  * Class names are UpperCamelCase
  * Module names are all lowercase, underscores should be avoided.

To help distinguish users between properties and methods, both should be carefully named: properties should clearly be nouns, methods should clearly be verbs.


### Attributes, properties and methods

There are no public attributes; attributes are made public via a property, such that it can be
properly documented, inputs can be checked, and it can be decorated if necessary.

We make use of properties where we can. As a rule of thumb, in case there is a value that can be get (and set), there should be a property, unless setting/getting that value would take a long time.

Here are a few ways to use properties, we should pick one and use that throughout:

    class Example(object):   
        
        def _get_spam(self):
            return self._spam
        def _set_spam(self, value):
            self._spam = value
        spam = property(_get_spam, _set_spam, None, "Docstring goes here?")
        
        @Property
        def foo():
            """ Docstring goes here.
            """
            fget(self):
                return self._foo
            fset(self, value):
                self._foo = value
            return locals() # Necessary at least with the best Property decorator that I know of
        
         @property
         def bar(self):
             """ Docstring goes here.
             """
             return self._bar
         @bar.setter
         def bar(self, value):
              self._bar = value

I prefer the middle one, but the last one makes sense as well.


### Private stuff

Use of private attributes should ideally be limited to within the class that defines them and classes that are defined in the same module. Private attributes are in no way part of the public API.

