# custom_file_dialog

***version: v1.0.8***

File dialogs customized by a JSON file.

## object `CFDType` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L25)]

Singleton object of the type `_CFDType`, containing the types of custom file dialogs (CFD) defined in the source JSON file.

<br>

## function `get_cfd_types()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L28)]

```python
def get_cfd_types(fetch_data: bool = False) -> list[str | CFDData]
```
Returns the available custom file dialog (CFD) types.

<u>Parameters:</u>
- _fetch_data_: A flag requesting the CFDData objects themselves. The default is False.

<br>

## function `merge_json()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L41)]

```python
def merge_json(path: str) -> None
```
Takes an external JSON dialog data file and merges its contents to the package's own file. This way if you create dialogs you can reuse them in another project.

<u>Parameters:</u>
- _path_: Path to the external JSON dialog data file.

<br>

## dataclass `CFDData` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L80)]

Data describing a configuration for a given custom file dialog (CFD).

<u>Parameters:</u>
- _path_id_: Unique text identifier of the path.
- _window_title_: Title to set for the dialog.
- _dialog_type_: Numeric identifier for open/save file or open directory.
- _file_type_filter_: String filter for file handler dialogs (e.g. "JSON (*.json)").
- _path_: Absolute path to start browsing from.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L97)]
```python
def __eq__(self, other) -> bool
```
Custom comparison rule, comparing each field.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L106)]
```python
def soft_eq(self, other) -> bool
```
Custom soft comparison rule, comparing only the ID.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L115)]
```python
@property
def as_dict(self) -> dict
```
Returns a dictionary containing the set values.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L121)]
```python
@classmethod
def from_dict(cls, src: dict) -> PathData
```
Returns an instance built from a dictionary.

<u>Parameters:</u>
- _src_: A dictionary containing data to build an instance, extracted from the handled JSON file.

<br>

## function `_import_json()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L131)]

```python
def _import_json(full_id_key: bool = False) -> dict[str, CFDData] | None
```
Imports data from the handled JSON file.

<u>Parameters:</u>
- _full_id_key_: A flag marking whether to keep the full ID as key or to format it (default) beforehand.

<u>Returns:</u> A dictionary with keys of path IDs and values of CFDData objects, imported from the handled JSON file (or None if there is no such file).

<br>

## class `_FileDialogDataEditor(QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L162)]

An editor for developer use.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L165)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L178)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L226)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L235)]
```python
def _export_json(self) -> None
```
Exports data to the handled JSON file.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L246)]
```python
def _reset_inputs(self) -> None
```
Resets the input fields to their default values.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L256)]
```python
def _slot_new_type_toggled(self) -> None
```
Sets the visibility of the type selector based on the control combobox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L265)]
```python
def _slot_type_selection_changed(self) -> None
```
Updates the GUI according to the control combobox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L278)]
```python
def _update_type_list_combobox(self) -> None
```
Updates the combobox from the type list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L287)]
```python
def _slot_delete_data(self) -> None
```
Attempts to delete the set data, updating the GUI.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L308)]
```python
def _slot_export_data(self) -> None
```
Adds the set data to the stored dictionary and exports it, updating the GUI.

<br>

## class `_CFDType(metaclass=Singleton)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L333)]

A class for Enum-like access to custom file dialog (CFD) types.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L336)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L341)]
```python
def __getattr__(self, name: str) -> PathData | None
```
Returns a CFDData object identified by the passed string if there are CFD types loaded.

<u>Parameters:</u>
- _name_: The unique identifier of a path.

<br>

## function `custom_dialog()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L353)]

```python
def custom_dialog(parent: QWidget, cfd_data: CFDData, custom_title: str = None) -> tuple[bool, str | None]
```
Opens a file dialog of the requested type.

<u>Parameters:</u>
- _parent_: The widget from which the dialog is requested.
- _cfd_data_: An object defining the appearance and path of the dialog.
- _custom_title_: A custom title for the dialog. The default is None, which means that the one defined in the 'path_data' is used.

<u>Returns:</u> A tuple containing the success flag and the selected path or None if the selection is unsuccessful.

<br>

## function `write_stub()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/custom_file_dialog.py#L459)]

```python
def write_stub() -> None
```
Writes the stub file to the project directory if it doesn't exist already or if an external stub file directory is set it creates a new stub file there (and deletes the package's own) or overrides the existing one.