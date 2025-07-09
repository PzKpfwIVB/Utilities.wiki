# custom_file_dialog

***version: v1.0.7***

File dialogs customized by a JSON file.

## object `PathTypes`

Singleton object of the type `_PathTypes`, containing the types defined in the source JSON file.

<br>

## function `get_path_types()`

```python
def get_path_types(fetch_data: bool = False) -> list[str | PathData]
```
Returns the available path types.

<u>Parameters:</u>
- _fetch_data_: A flag requesting the PathData objects themselves. The default is False.

<br>

## function `merge_json()`

```python
def merge_json(path: str) -> None
```
Takes an external JSON dialog data file and merges its contents to the package's own file. This way if you create dialogs you can reuse them in another project.

<u>Parameters:</u>
- _path_: Path to the external JSON dialog data file.

<br>

## dataclass `PathData`

Data describing a configuration for a given path.

<u>Parameters:</u>
- _path_id_: Unique text identifier of the path.
- _window_title_: Title to set for the dialog.
- _dialog_type_: Numeric identifier for open/save file or open directory.
- _file_type_filter_: String filter for file handler dialogs (e.g. "JSON (*.json)").
- _path_: Absolute path to start browsing from.

<br>

```python
def __eq__(self, other) -> bool
```
Custom comparison rule, comparing each field.

<br>

```python
def soft_eq(self, other) -> bool
```
Custom soft comparison rule, comparing only the ID.

<br>

```python
@property
def as_dict(self) -> dict
```
Returns a dictionary containing the set values.

<br>

```python
@classmethod
def from_dict(cls, src: dict) -> PathData
```
Returns an instance built from a dictionary.

<u>Parameters:</u>
- _src_: A dictionary containing data to build an instance, extracted from the handled JSON file.

<br>

## function `_import_json()`

```python
def _import_json(full_id_key: bool = False) -> dict[str, PathData] | None
```
Imports data from the handled JSON file.

<u>Parameters:</u>
- _full_id_key_: A flag marking whether to keep the full ID as key or to format it (default) beforehand.

<u>Returns:</u> A dictionary with keys of path IDs and values of PathData objects, imported from the handled JSON file (or None if there is no such file).

<br>

## class `_FileDialogDataEditor(QDialog)`

An editor for developer use.

```python
def __init__(self) -> None
```
Initializer for the class.

<br>

```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

```python
def _export_json(self) -> None
```
Exports data to the handled JSON file.

<br>

```python
def _reset_inputs(self) -> None
```
Resets the input fields to their default values.

<br>

```python
def _slot_new_type_toggled(self) -> None
```
Sets the visibility of the type selector based on the control combobox.

<br>

```python
def _slot_type_selection_changed(self) -> None
```
Updates the GUI according to the control combobox.

<br>

```python
def _update_type_list_combobox(self) -> None
```
Updates the combobox from the type list.

<br>

```python
def _slot_delete_data(self) -> None
```
Attempts to delete the set data, updating the GUI.

<br>

```python
def _slot_export_data(self) -> None
```
Adds the set data to the stored dictionary and exports it, updating the GUI.

<br>

## class `_PathTypes(metaclass=Singleton)`

```python
def __init__(self) -> None
```
Initializer for the class.

<br>

```python
def __getattr__(self, name: str) -> PathData | None
```
Returns PathData identified by the passed string if there are path types loaded.

<u>Parameters:</u>
- _name_: The unique identifier of a path.

<br>

## function `custom_dialog()`

```python
def custom_dialog(parent: QWidget, path_data: PathData, custom_title: str = None) -> tuple[bool, str | None]
```
Opens a file dialog of the requested type.

<u>Parameters:</u>
- _parent_: The widget from which the dialog is requested.
- _path_data_: An object defining the appearance and path of the dialog.
- _custom_title_: A custom title for the dialog. The default is None, which means that the one defined in the 'path_data' is used.

<u>Returns:</u> A tuple containing the success flag and the selected path or None if the selection is unsuccessful.