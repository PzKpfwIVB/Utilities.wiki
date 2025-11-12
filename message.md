# message

***version: v1.0.5***

## object `MessageBoxType` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L31)]

Singleton object of the type `_MessageBoxType`, containing the types defined in the source JSON file.

<br>

## function `get_messagebox_types()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L42)]

```python
def get_messagebox_types(fetch_data: bool = False) -> list[str | _MessageBoxData]
```
Returns the available messagebox types.

<u>Parameters:</u>
- _fetch_data_: A flag requesting the _MessageBoxData objects themselves. The default is False.

<br>

## function `merge_json()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L56)]

```python
def merge_json(path: str) -> None
```
Takes an external JSON messagebox type file and merges its contents to the package's own file. This way if you create messageboxes you can reuse them in another project.

<u>Parameters:</u>
- _path_: Path to the external JSON messagebox type file.

<br>

## dataclass `_MessageBoxData` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L96)]

Settings defining the appearance of a QMessageBox.

<u>Parameters:</u>
- _icon_: The icon to set for the message box.
- _title_: The title to set for the message box window.
- _text_: The text content to set for the message box.
- _buttons_: A list of standard buttons to set for the message box.
- _flags_: A list of flags to set for the message box defining its behaviour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L113)]
```python
def __post_init__(self) -> None
```
Adds the correct default values where they are mutable.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L123)]
```python
def __eq__(self, other) -> bool
```
Custom comparison rule, comparing each field.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L132)]
```python
def merged_bits(self, attr: str) -> QMessageBox.StandardButton | Qt.WindowType
```
Merges the bits of either `buttons` or `flags` and returns.

<u>Parameters:</u>
- _attr_: The requested attribute (`buttons` or `flags`) as a string.

<u>Returns:</u> An Enum subclass (concrete type based on `attr`) with the merged value.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L153)]
```python
@property
def as_dict(self) -> dict
```
Returns the data content as a dictionary.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L163)]
```python
@classmethod
def from_dict(cls, src: dict) -> _MessageBoxData
```
Returns an instance built from a dictionary.

<u>Parameters:</u>
- _src_: A dictionary containing data to build an instance, extracted from the handled JSON file.

<br>

## dataclass `_MessageBoxCategories(metaclass=Singleton)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L178)]

A constant dataclass for holding parameters of the four basic categories of message boxes and an additional custom type. (It's not an Enum-subclass because the fields are mutable.)

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L190)]
```python
def __post_init__(self) -> None
```
Creates mutable values after initialization.

<br>

## class `_MessageBoxType(metaclass=Singleton)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L206)]

A collection of predefined types of messagebox.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L209)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L215)]
```python
def __getattr__(self, name: str) -> Any
```
Handles an attribute access request.

<u>Parameters:</u>
- _name_: The name of the requested attribute.

<u>Returns:</u> A stored `_MessageBoxData` object or an attribute of the internal dictionary.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L229)]
```python
def __setattr__(self, key: str, value: _MessageBoxData | None) -> None
```
Handles an attribute setting request.

<u>Parameters:</u>
- _key_: The name of the attribute whose value is to be set.
- _value_: The value to set for the attribute.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L241)]
```python
def __setitem__(self, key: str, value: _MessageBoxData) -> None
```
Sets a new set of message box data for the internal dictionary by accessing with '[]'.

<u>Parameters:</u>
- _key_: The type ID to set the data to.
- _value_: The message box data to set.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L255)]
```python
def __delitem__(self, key: str) -> None
```
Deletes a set of message box data from the internal dictionary.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L262)]
```python
def import_types(self) -> None
```
Imports types from the handled JSON file.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L276)]
```python
def export_types(self) -> None
```
Exports types to the handled JSON file.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L286)]
```python
def is_empty(self) -> bool
```
Returns True if there are no defined types, False if there are.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L291)]
```python
def converted_keys(self) -> list[str]
```
Returns the keys converted to a list of space-separated and capitalized strings.

<br>

## class `_OrderedSelectionList(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L301)]

A widget where an ordered selection can be made from a combobox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L304)]
```python
def __init__(self, list_name: str, items: list, add: str, remove: str) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _list_name_: String identifier of the list set to a label.
- _items_: A list of items to set for the combobox.
- _add_: Text to set for the add button.
- _remove_: Text to set for the remove button.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L324)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L352)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L358)]
```python
def _slot_add_item(self) -> None
```
Adds the current item of the combobox to the selection list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L365)]
```python
def _slot_remove_item(self) -> None
```
Removes the currently selected item from the selection list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L371)]
```python
def set_selection(self, new_selection: list[str]) -> None
```
Resets the selection list by the provided items.

<u>Parameters:</u>
- _new_selection_: The new items to set to the selection list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L383)]
```python
@property
def selection_str(self) -> list[str]
```
Returns the string content of the selection list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L390)]
```python
@property
def selection_idx(self) -> list[int]
```
Returns the selection list encoded by the order of the source item list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L397)]
```python
def setEnabled(self, new_state: bool) -> None
```
Sets the enabled state of the child widgets.

<u>Parameters:</u>
- _new_state_: The new enabled state to set.

<br>

## class `_MessageBoxTypeCreator(QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L409)]

A dialog for defining custom messagebox types / editing existing ones.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L414)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L427)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L507)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L520)]
```python
def _slot_set_control_states(self) -> None
```
Updates the controls' enabled state based on the state of the checkbox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L553)]
```python
def _slot_update_by_combobox(self) -> None
```
Updates the dialog according to the controlling combobox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L567)]
```python
def _get_as_messageboxdata(self) -> _MessageBoxData
```
Returns a MessageBoxData object built from the settings made in the dialog.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L582)]
```python
def _slot_test_settings(self) -> None
```
Creates a message box dialog based on the settings.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L589)]
```python
def _slot_export_settings(self) -> None
```
Exports the currently set type and updates the dialog accordingly.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L610)]
```python
def _slot_delete_settings(self) -> None
```
Deletes the currently selected type and updates the dialog accordingly.

<br>

## function `message()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L634)]

```python
def message(parent: QWidget, mbd: _MessageBoxData, custom_text: str = None) -> QMessageBox.StandardButton
```
Shows a modal QMessageBox with preset content (or custom text) and a custom theme.

<u>Parameters:</u>
- _parent_: The parent widget calling for the message dialog.
- _mbd_: MessageBox data to define the appearance of the created window.
- _custom_text_: Overrides the preset text. The default is None, having no effect.

<u>Returns:</u> The clicked standard button (or its equal if the dialog was just closed).

<br>

## function `write_stub()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/message.py#L714)]

```python
def write_stub() -> None
```
Writes the stub file to the project directory if it doesn't exist already or if an external stub file directory is set it creates a new stub file there (and deletes the package's own) or overrides the existing one.