# general
***Version: v1.1.3***

A module for general utilities for the package.

## class `BijectiveDict` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L22)]

A custom dictionary providing bijective mapping between a main type and a hashable secondary type. It works like a two-way dictionary as in each key-value pair is a value-key pair as well. The `keys()` method returns all keys, or optionally just the primary ones, while the `values()` method returns all values or optionally just the secondary ones (classic keys and values).

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L28)]
```python
def __init__(self, primary_type: type) -> None
```
Initializer for the class.

<u>Parameters</u>:
- _primary_type_: The type of the main keys for keys() and values().

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L38)]
```python
def __getitem__(self, item: Any) -> Any
```
Returns a value from the internal dictionary accessed with '[]' (either of the main or the secondary type).

<u>Parameters:</u>
- _item_: The key whose associated value is to be returned.

<u>Returns:</u> The (primary/secondary type) value associated with the key.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L50)]
```python
def __setitem__(self, key: Any, value: Any) -> None
```
Sets/updates a key-value pair in a bijective way.

<u>Parameters:</u>
- _key_: Usually the object of primary type.
- _value_: Usually the object of secondary type.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L66)]
```python
def __delitem__(self, item: Any) -> None
```
Deletes a key-value pair in a bijective way.

<u>Parameters:</u>
- _item_: Usually the object of primary type.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L75)]
```python
def __len__(self) -> int
```
Returns the adjusted size of the internal dictionary.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L80)]
```python
def __repr__(self) -> str
```
Returns the repr of the internal dictionary.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L85)]
```python
def keys(self, primary_only: bool = True) -> list | tuple[list, list]
```
Returns the keys of the internal dictionary.

<u>Parameters:</u>
- _primary_only_: A flag to only return the keys of the primary type (default behaviour).

<u>Returns:</u> Either a list of keys of the primary type or additionally a list of keys of the secondary type.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L106)]
```python
def values(self, secondary_only: bool = True) -> list | tuple[list, list]
```
Returns the values of the internal dictionary.

<u>Parameters:</u>
- _secondary_only_: A flag to only return the keys of the secondary type (default behaviour).

<u>Returns:</u> Either a list of values of the secondary type or additionally (as the first item of the return tuple) a list of values of the primary type.

<br>

Example usage (from the `colours` module):
```python
class _Colours(metaclass=Singleton):
    """ A src of colours of the standard R colour palette. """

    def __init__(self) -> None:
        """ Initializer for the class. """

        with open(os.path.join(_PACKAGE_DIR, 'colour_list.json'), 'r') as f:
            colours = json.load(f)

            self._colours_int = BijectiveDict(int)
            self._colours_str = BijectiveDict(str)
            for idx, colour_data in enumerate(colours):
                colour = Colour(colour_data['name'], *colour_data['rgb'])
                self._colours_int[idx] = colour
                self._colours_str[colour.name] = colour

    # === Code cut for demonstrational purposes ===

    def __getitem__(self, index: int | Colour | str) \
            -> int | Colour | tuple[Colour, int]:
        """
        Returns a value from one of the internal dictionaries accessed with '[]'
        (either of the main or the secondary type).

        :param index: The key whose associated value is to be returned.

        :returns: A Colour object, its index or a tuple of these, based on
            the type of the `index`.
        """

        if isinstance(index, int | Colour):
            return self._colours_int[index]
        else:  # str
            colour = self._colours_str[index]  # Might need to be moved to a f()
            return colour, self._colours_int[colour]  # (Colour, int)
```

The `_Colours` class provides multiple ways to access the stored colours: `self._colours_int` provides index-based, `self._colours_str` provides name-based access to colours. As shown in `__getitem__()`, when accessing either by an integer index or a colour object it returns the other, while when accessing by its name it returns a tuple of the colour object and the corresponding integer index.

<br>

## class `ReadOnlyDescriptor` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L129)]

Read-only descriptor for use with protected storage attributes.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L132)]
```python
def __set_name__(self, owner: type, name: str) -> None
```
Sets the name of the storage attribute.

<u>Parameters:</u>
- _owner_: The managed class.
- _name_: The managed attribute's name.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L141)]
```python
def __get__(self, instance: Any, instance_type: type = None) -> Any
```
Returns the value of the protected storage attribute.

<u>Parameters:</u>
- _instance_: An instance of the managed class (managed instance).
- _instance_type_: Reference to the managed class, unused here.

<u>Returns:</u> Either the descriptor object itself or the value in the storage attribute.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L156)]
```python
def __set__(self, instance: Any, value: Any) -> Never
```
Sets the value of the protected storage attribute (would, but read-only).

<u>Parameters:</u>
- _instance_: An instance of the managed class (managed instance).
- _value_: The value to set for the storage attribute.

<u>Raises:</u> AttributeError: Notifies the user about the attribute being read-only.

<br>

## class `SignalBlocker(Generic[_T])` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L176)]

Temporarily blocks the signals of the handled QObject.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L179)]
```python
def __init__(self, obj: _T) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _obj_: An object whose signals should be blocked temporarily.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L187)]
```python
def __enter__(self) -> _T
```
Blocks the signals of the handled QObject.

<u>Returns:</u> The handled object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L196)]
```python
def __exit__(self, exc_type: Type[BaseException] | None, exc_value: BaseException | None, traceback: TracebackType | None) -> None
```
Unblocks the signals of the handled QObject.

<br>

Example usage:
```python
with SignalBlocker(self._cmbTestCombobox) as obj:
    obj.setCurrentIndex(3)  # The `currentIndexChanged` signal is not emitted
```
Note that since it uses a generic type, type checkers will see the actual type of the blocked object (`obj`).

<br>

## class `Singleton(type)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L204)]

A metaclass making instance classes singletons.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L209)]
```python
def __call__(cls, *args, **kwargs) -> Any
```
Returns the existing instance or creates a new one.

<br>

## function `qt_connect()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L218)]

```python
def qt_connect(signal: Callable, slot: Callable, unique: bool = False) -> None
```
Connects a Qt signal to a slot method. It uses the new-style connection creation, while having a simple signature and removing the need to sprinkle 'type: ignore' around connections.

<u>Parameters:</u>
- _signal_: The signal of a Qt-object.
- _slot_: A method of a class serving as a slot for the signal.
- _unique_: Whether the connection should be set to unique. The default is False.

<br>

## function `resource_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L237)]

```python
def resource_path(relative_path: str) -> str
```
Get absolute path to resource (for apps built with PyInstaller).

<u>Parameters:</u>
- _relative_path_: A string representing a relative path to the requested resource.

<u>Returns:</u> The absolute path to the requested resource (as a simple string).

<br>

## function `parse_script()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L251)]

```python
def parse_script(filename: str) -> ast.Module
```
Parses a source code file and returns its AST.

<u>Parameters:</u>
- _filename_: The name of the file to parse.

<u>Returns:</u> The abstract syntax tree (AST) representation of the script passed to the function by its name, used for further processing in stub file generation.

<br>

## function `get_imports()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L265)]

```python
def get_imports(filename: str) -> str
```
Returns a formatted string containing imports of the given file.

<u>Parameters:</u>
- _filename_: The name of the script acquired by `__file__`.

<u>Returns:</u> A copy of the import list from the top of the file with 2 extra trailing carriage returns.

<br>

## function `get_functions()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L286)]

```python
def get_functions(filename: str, ignores: None | list[str] = None) -> list[str]
```
Returns a list of the names of functions defined in the file, excluding those in `ignores`.

<u>Parameters:</u>
- _filename_: The name of the script acquired by `__file__`.
- _ignores_: A list of function names to ignore. The default is None.

<u>Returns:</u> A list of function names by which the function objects themselves can be retrieved using the `globals()` of the caller script.

<br>

Example use:
```python
functions = [globals().get(func_name) for func_name
             in get_functions(__file__, ignores=['_init_module'])]
```

<br>

## function `get_classes()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L311)]

```python
def get_classes(filename: str, ignores: None | list[str] = None) -> dict[str, None | list[str]]
```
Returns a list of the names of classes defined in the file, excluding those in `ignores`.

<u>Parameters:</u>
- _filename_: The name of the script acquired by `__file__`.
- _ignores_: A list of class names to ignore. The default is None.

<u>Returns:</u> A list of class names by which the class types themselves can be retrieved using the `globals()` of the caller script.

<br>

Example use:
```python
classes = {globals().get(cls_name): signals
           for cls_name, signals in get_classes(__file__).items()}
```

<br>

## function `_stub_repr_function_like()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L347)]

```python
def _stub_repr_function_like(f: cached_property | FunctionType | MethodType, class_bound: bool) -> str
```
Creates a stub representation for a function-like object.

<u>Parameters:</u>
- _f_: The function-like object whose stub representation is to be made.
- _class_bound_: A flag to add 'self' to the representation.

<u>Returns:</u> The stub representation of the input function-like object.

<br>

## function `stub_repr()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/general.py#L408)]

```python
def stub_repr(obj: object, signals: list[str] | None = None, extra_cvs: str | None = None, add_getattr: bool = False) -> str
```
Creates a specifically formatted stub representation of an object. Static methods must be changed to class methods for them to be compatible with the function (which cannot yet handle static methods). Dunder methods are usually not included (apart from `__init__` or when requested a special `__getattr__`.)

<u>Parameters:</u>
- _obj_: The object whose stub representation is to be made.
- _signals_: A list of strings representing the (Qt) signals of the object, as `[sigName(carriedType1, ...)]`. The default is None.
- _extra_cvs_: A string of extra class variables that are not defined as CVs in the source code. The default is None.
- _add_getattr_: A flag for adding a special `__getattr__` method to the repr. For public Qt-based classes, it needs so that the static type checker does not warn about variables declared outside `__init__`. The default is False.

<br>

These stub creator functions are for internal use mainly but you can see examples for their usage at the bottom of modules in the `write_stub()` functions.