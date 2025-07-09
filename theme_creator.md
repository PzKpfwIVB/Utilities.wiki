# theme_creator

***version: v1.0.4***

A module for a theme creator dialog.

<br>

## class `_ColourSetter(QWidget)`

A widget for colour selection or manual colour setting.

<br>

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
@property
def colour(self) -> QColor
```
Returns the stored colour.

<br>

```python
@colour.setter
def colour(self, new_colour: QColor) -> None
```
Updates the stored colour and its associated widgets.

<u>Parameters:</u>
- _new_colour_: The new colour to set.

<br>

```python
def set_enabled(self, new_state: bool) -> None
```
Sets the enabled state of the controls.

<u>Parameters:</u>
- _new_state_: The new enabled state to set.

<br>

```python
def _slot_update_selector(self) -> None
```
Updates which selector is shown based on the control checkbox.

<br>

```python
def _set_colour_label(self) -> None
```
Sets the pixmap of the colour's display label.

<br>

```python
def _slot_colour_selector(self) -> None
```
Shows a colour selector dialog.

<br>

```python
def catch_signal(button_id, colour) -> None
```
Catches the signal carrying the newly set colour. (Nested function inside `_slot_colour_selector()`.)

<u>Parameters:</u>
- _button_id_: The caller button's ID, unused here.
- _colour_: The colour to set.

<br>

```python
def _update_spinboxes(self) -> None
```
Updates the values of spinboxes by the stored colour.

<br>

```python
def _update_colour(self) -> None
```
Updates the stored colour and its display label according to the sender.

<br>

## class `_ThemePreview(QWidget)`

A widget for previewing a theme.

<br>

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

## class `ThemeCreator(QDialog)`

A dialog for creating a custom widget theme / editing existing ones.

<br>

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
def _slot_use_existing_theme(self) -> None
```
Updates the controls' enabled state based on the state of the checkbox.

<br>

```python
def _slot_update_by_combobox(self, index: int) -> None
```
Updates the preview based on the selection made in the combobox.

<u>Parameters:</u>
- _index_: The index of the item selected in the combobox.

<br>

```python
def _slot_update_by_custom_colours(self) -> None
```
Updates the preview based on the set custom colours.

<br>

```python
def _slot_export_theme(self) -> None
```
Exports the currently set custom theme and updates the dialog accordingly.

<br>

```python
def _slot_delete_theme(self) -> None
```
Deletes the currently viewed theme's JSON file and updates the dialog accordingly.