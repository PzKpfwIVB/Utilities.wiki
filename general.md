# general
***Version: v1.1.2***

A module for general utilities for the package.

## class `BijectiveDict`

A custom dictionary providing bijective mapping between a main type and a
hashable secondary type. It works like a two-way dictionary as in you can each
key-value pair is a value-key pair as well. The `keys()` method returns all
keys, or optionally just the primary ones, while the `values()` method returns
all values or optionally just the secondary ones (classic keys and values).

```python
def __init__(self, primary_type: type) -> None
```
Initializer for the class.

<u>Parameters</u>:
- _primary_type_: The type of the main keys for keys() and values().

<br>

```python
def __getitem__(self, item: Any) -> Any
```
Returns a value from the internal dictionary accessed with '[]' (either of the main or the secondary type).

<u>Parameters:</u>
- _item_: The key whose associated value is to be returned.

<u>Returns:</u> The (primary/secondary type) value associated with the key.

<br>

```python
def __setitem__(self, key: Any, value: Any) -> None
```
Sets/updates a key-value pair in a bijective way.

<u>Parameters:</u>
- _key_: Usually the object of primary type.
- _value_: Usually the object of secondary type.

<br>

```python
def __delitem__(self, item: Any) -> None
```
Deletes a key-value pair in a bijective way.

<u>Parameters:</u>
- _item_: Usually the object of primary type.

<br>

```python
def __len__(self) -> int
```
Returns the adjusted size of the internal dictionary.

<br>

```python
def __repr__(self) -> str
```
Returns the repr of the internal dictionary.

<br>

```python
def keys(self, primary_only: bool = True) -> list | tuple[list, list]
```
Returns the keys of the internal dictionary.

<u>Parameters:</u>
- _primary_only_: A flag to only return the keys of the primary type (default behaviour).

<u>Returns:</u> Either a list of keys of the primary type or additionally a list of keys of the secondary type.

<br>

```python
def values(self, secondary_only: bool = True) -> list | tuple[list, list]
```
Returns the values of the internal dictionary.

<u>Parameters:</u>
- _secondary_only_: A flag to only return the keys of the secondary type (default behaviour).

<u>Returns:</u> Either a list of values of the secondary type or additionally (as the first item of the return tuple) a list of values of the primary type.

<br>

## class `ReadOnlyDescriptor`

Read-only descriptor for use with protected storage attributes.

```python
def __set_name__(self, owner: type, name: str) -> None
```
Sets the name of the storage attribute.

<u>Parameters:</u>
- _owner_: The managed class.
- _name_: The managed attribute's name.

<br>

```python
def __get__(self, instance: Any, instance_type: type = None) -> Any
```
Returns the value of the protected storage attribute.

<u>Parameters:</u>
- _instance_: An instance of the managed class (managed instance).
- _instance_type_: Reference to the managed class, unused here.

<u>Returns:</u> Either the descriptor object itself or the value in the storage attribute.

<br>

```python
def __set__(self, instance: Any, value: Any) -> Never
```
Sets the value of the protected storage attribute (would, but read-only).

<u>Parameters:</u>
- _instance_: An instance of the managed class (managed instance).
- _value_: The value to set for the storage attribute.

<u>Raises:</u> AttributeError: Notifies the user about the attribute being read-only.

<br>

## class `SignalBlocker(Generic[_T])`

Temporarily blocks the signals of the handled QObject.

```python
def __init__(self, obj: _T) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _obj_: An object whose signals should be blocked temporarily.

<br>

```python
def __enter__(self) -> _T
```
Blocks the signals of the handled QObject.

<u>Returns:</u> The handled object.

<br>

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

## class `Singleton(type)`

A metaclass making instance classes singletons.

```python
def __call__(cls, *args, **kwargs) -> Any
```
Returns the existing instance or creates a new one.

<br>

## function `qt_connect()`

```python
def qt_connect(signal: Callable, slot: Callable, unique: bool = False) -> None
```
Connects a Qt signal to a slot method. It uses the new-style connection creation, while having a simple signature and removing the need to sprinkle 'type: ignore' around connections.

<u>Parameters:</u>
- _signal_: The signal of a Qt-object.
- _slot_: A method of a class serving as a slot for the signal.
- _unique_: Whether the connection should be set to unique. The default is False.

<br>

## function `resource_path()`

```python
def resource_path(relative_path: str) -> str
```
Get absolute path to resource (for apps built with PyInstaller).

<u>Parameters:</u>
- _relative_path_: A string representing a relative path to the requested resource.

<u>Returns:</u> The absolute path to the requested resource (as a simple string).

<br>

## function `_stub_repr_function_like()`

```python
def _stub_repr_function_like(f: cached_property | FunctionType | MethodType, class_bound: bool) -> str
```
Creates a stub representation for a function-like object.

<u>Parameters:</u>
- _f_: The function-like object whose stub representation is to be made.
- _class_bound_: A flag to add 'self' to the representation.

<u>Returns:</u> The stub representation of the input function-like object.

<br>

## function `stub_repr()`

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

These stub creator functions are for internal use mainly but you can see examples for their usage at the bottom of modules in the `_init_module()` functions.