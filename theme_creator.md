# theme_creator

***version: v1.0.5***

A module for a theme creator dialog.

<br>

## class `_ColourSetter(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L30)]

A widget for colour selection or manual colour setting.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L33)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L43)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L93)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L102)]
```python
@property
def colour(self) -> QColor
```
Returns the stored colour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L108)]
```python
@colour.setter
def colour(self, new_colour: QColor) -> None
```
Updates the stored colour and its associated widgets.

<u>Parameters:</u>
- _new_colour_: The new colour to set.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L118)]
```python
def set_enabled(self, new_state: bool) -> None
```
Sets the enabled state of the controls.

<u>Parameters:</u>
- _new_state_: The new enabled state to set.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L129)]
```python
def _slot_update_selector(self) -> None
```
Updates which selector is shown based on the control checkbox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L137)]
```python
def _set_colour_label(self) -> None
```
Sets the pixmap of the colour's display label.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L144)]
```python
def _slot_colour_selector(self) -> None
```
Shows a colour selector dialog.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L147)]
```python
def catch_signal(button_id, colour) -> None
```
Catches the signal carrying the newly set colour. (Nested function inside `_slot_colour_selector()`.)

<u>Parameters:</u>
- _button_id_: The caller button's ID, unused here.
- _colour_: The colour to set.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L161)]
```python
def _update_spinboxes(self) -> None
```
Updates the values of spinboxes by the stored colour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L169)]
```python
def _update_colour(self) -> None
```
Updates the stored colour and its display label according to the sender.

<br>

## class `_ThemePreview(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L184)]

A widget for previewing a theme.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L187)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L194)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

## class `ThemeCreator(QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L232)]

A dialog for creating a custom widget theme / editing existing ones.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L235)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L245)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L306)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L317)]
```python
def _slot_use_existing_theme(self) -> None
```
Updates the controls' enabled state based on the state of the checkbox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L335)]
```python
def _slot_update_by_combobox(self, index: int) -> None
```
Updates the preview based on the selection made in the combobox.

<u>Parameters:</u>
- _index_: The index of the item selected in the combobox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L353)]
```python
def _slot_update_by_custom_colours(self) -> None
```
Updates the preview based on the set custom colours.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L362)]
```python
def _slot_export_theme(self) -> None
```
Exports the currently set custom theme and updates the dialog accordingly.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L387)]
```python
def _slot_delete_theme(self) -> None
```
Deletes the currently viewed theme's JSON file and updates the dialog accordingly.

<br>

## function `write_stub()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme_creator.py#L443)]

```python
def write_stub() -> None
```
Writes the stub file to the project directory if it doesn't exist already or if an external stub file directory is set it creates a new stub file there (and deletes the package's own) or overrides the existing one.