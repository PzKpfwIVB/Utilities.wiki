# colours

***version: v1.3.9***

A module for adding the standard R colour palette to Qt applications.


## function `text_colour_threshold()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L43)]

```python
def text_colour_threshold() -> int
```
Returns the threshold which represents the average intensity of colour channels above which the text should be black, while at or below it should be white.

<br>

## function `set_text_colour_threshold()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L53)]

```python
def set_text_colour_threshold(new_value: int) -> None
```
Sets the threshold which represents the average intensity of colour channels above which the text should be black, while at or below it should be white.

<u>Parameters:</u>
- _new_value_: The new 8-bit threshold to set.

<br>

## function `icon_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L66)]

```python
def icon_file_path() -> str
```
Returns the path for the icon file to be used in the dialogs.

<br>

## function `set_icon_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L72)]

```python
def set_icon_file_path(new_path: str = '') -> None
```
Sets the path for the icon file to be used in the dialogs.

<u>Parameters:</u>
- _new_path_: The new path to set for the windows. The default is an empty string, leading to the default icon.

<br>

## function `extended_default()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L83)]

```python
def extended_default() -> bool
```
Returns the flag controlling the default tab of the colour selector.

<br>

## function `set_extended_default()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L89)]

```python
def set_extended_default(new_default: bool) -> None
```
Returns the flag controlling the default tab of the colour selector.

<u>Parameters:</u>
- _new_default_: The new flag to set.

<br>

## function `scale_json_to_list()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L99)]

```python
def scale_json_to_list(src: str) -> list[QColor]
```
Takes a path to a JSON scale file, imports then converts it to a list of `QColor` objects.

<u>Parameters:</u>
- _src_: Path to the JSON file containing scale data.

<br>

## class `Colour` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L113)]

A class to represent an RGB colour.

<u>Class variables:</u>
- _name_: The name of the colour (read-only).
- _r_: The red value of the colour (read-only).
- _g_: The green value of the colour (read-only).
- _b_: The blue value of the colour (read-only).

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L127)]
```python
def __init__(self, name: str = 'white', r: int = 255, g: int = 255, b: int = 255) -> None
```
Initializer for the class. By default, it creates a white object.

<u>Parameters:</u>
- _name_: The name of the colour. The default value is 'white'.
- _r_: The 8-bit red value of the colour. The default value is 255.
- _g_: The 8-bit green value of the colour. The default value is 255.
- _b_: The 8-bit blue value of the colour. The default value is 255.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L142)]
```python
def __repr__(self) -> str
```
Returns the repr of the object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L147)]
```python
def __eq__(self, other: Any) -> bool
```
Performs an equality comparison with another object.

<u>Parameters:</u>
- _other_: The other object to which the instance is to be compared.

<u>Returns:</u> The result of a channel-wise comparison between the objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L166)]
```python
def __iter__(self) -> Iterator[int]
```
Makes the object iterable. (Yields the R, G, B channels in this order.)

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L172)]
```python
def __hash__(self) -> int
```
Returns a hash created from the name and RGB values of the instance. (So it can be used in a `BijectiveDict`.)

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L180)]
```python
@cached_property
def as_rgb(self) -> str
```
Returns a string representation of the colour as [R, G, B].

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L186)]
```python
@cached_property
def as_hex(self) -> str
```
Returns the hexadecimal representation of the colour as '#RRGGBB'.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L193)]
```python
def as_qt(self, negative: bool = False) -> QColor
```
Returns a QColor object with the same RGB values (or its negative).

<u>Parameters:</u>
- _negative_: A flag to request the negative of the colour. The default is False.

<u>Returns:</u> A QColor object with the same RGB values as the instance.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L208)]
```python
def colour_box(self, width: int = 20, height: int = 20) -> QIcon
```
Returns a colour box as a QIcon with the requested size.

<u>Parameters:</u>
- _width_: The requested width of the colour box. The default is 20 pixels.
- _height_: The requested height of the colour box. The default is 20 pixels.

<u>Returns:</u> A QIcon of a given size with the colour of the instance.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L224)]
```python
def text_colour(self) -> Qt.GlobalColor
```
Returns the (black/white) QColor that's appropriate to write with on the background with the given colour.

<br>

## class `_Colours(metaclass=Singleton)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L236)]

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L239)]
```python
def __init__(self) -> None:
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L252)]
```python
def __getattr__(self, name: str) -> Any
```
Handles an attribute access request.

<u>Parameters:</u>
- _name_: The name of the requested attribute.

<u>Returns:</u> A stored colour or an attribute of one of the internal dictionaries.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L266)]
```python
def __iter__(self) -> Iterator[Colour]
```
Makes the object iterable.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L272)]
```python
def __getitem__(self, index: int | Colour | str) -> int | Colour | tuple[Colour, int]
```
Returns a value from one of the internal dictionaries accessed with '[]' (either of the main or the secondary type).

<u>Parameters:</u>
- _index_: The key whose associated value is to be returned.

<u>Returns:</u> A `Colour` object, its index or a tuple of these, based on the type of the `index`.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L290)]
```python
def index(self, name: str) -> int
```
Returns the index of a given colour in the src.

<u>Parameters:</u>
- _name_: The name of the colour to look up.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L298)]
```python
def colour_at(self, idx: int) -> Colour
```
Returns the colour at the given numeric index.

<u>Parameters:</u>
- _idx_: The numeric index to look up.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L306)]
```python
def from_qt(self, qc: QColor) -> Colour
```
Returns an existing colour or an unnamed custom one.

<u>Parameters:</u>
- _qc_: The Qt colour based on which the search is to be conducted.

<br>

## dataclass `_ColourBoxData` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L322)]

Data for an individual colour box in the drawer widget.

<u>Parameters:</u>
- _row_: The row in which to draw the colour box.
- _column_: The column in which to draw the colour box.
- _colour_: The colour of the colour box. The default is None, resulting in white.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L335)]
```python
def __post_init__(self) -> None
```
Adds the default white colour.

<br>

## dataclass `_ColourScaleData` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L343)]

Metadata and colour list of a colour scale.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L350)]
```python
def import_from_json(self, path: str) -> None
```
Import a JSON file and parse its data.

<u>Parameters:</u>
- _path_: The source path of the JSON file.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L360)]
```python
def export_to_json(self, path: str) -> None
```
Exports contents as a JSON file to the requested destination.

<u>Parameters:</u>
- _path_: The destination path of the JSON file.

<br>

## class `_ColourBoxDrawer(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L371)]

A selector widget showing all the colours as a grid of colour boxes.

<u>Signals:</u>
- _colourSelected_: A signal carrying the index of the selected colour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L379)]
```python
def __init__(self, default_colour: Colour) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _default_colour_: The default colour the combobox icon should be set to.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L404)]
```python
@property
def selection(self) -> Colour
```
Returns the currently selected or the default colour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L413)]
```python
@selection.setter
def selection(self, new_selection: _ColourBoxData) -> None
```
Sets a new selection (made by an external sender).

<u>Parameters:</u>
- _new_selection_: The new selection to set.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L421)]
```python
def mousePressEvent(self, event: QMouseEvent) -> None
```
Handles colour selection graphically and by emitting a signal.

<u>Parameters:</u>
- _event_: The mouse event that triggered the method.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L439)]
```python
def keyPressEvent(self, event: QKeyEvent) -> None
```
Handles colour selection graphically and by emitting a signal. (Makes it possible to navigate the extended colour selector using the arrow keys.)

<u>Parameters:</u>
- _event_: The mouse event that triggered the method.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L476)]
```python
def paintEvent(self, event: QPaintEvent) -> None
```
Prints the colour boxes and the selection rectangle.

<u>Parameters:</u>
- _event_: The paint event that triggered the method.

<br>

## class `_ColourSelectorMixin` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L496)]

Mixin class for the colour selector.

<u>Signals:</u>
- _colourChanged_: A signal carrying the button ID and the new colour.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L504)]
```python
def __init__(self, button_id: int = 0, default_colour: Colour = Colour(), widget_theme: ThemeParameters = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _button_id_: An ID for the button to which the instance corresponds. The default is 0.
- _default_colour_: The default colour the combobox icon should be set to. The default is white.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L535)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L628)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L645)]
```python
@property
def theme(self) -> ThemeParameters
```
Returns the parameters of the theme set for this object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L651)]
```python
@theme.setter
def theme(self, new_theme: ThemeParameters) -> None
```
Sets a new set of parameters defining a theme to this object.

<u>Parameters:</u>
- _new_theme_: The new theme to set for the widget.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L659)]
```python
def _slot_tab_changed(self, index: int) -> None
```
Handles tab changes.

<u>Parameters:</u>
- _index_: The index of the new tab.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L668)]
```python
def _slot_filter(self) -> None
```
Filters the colour list based on the text in line edit.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L682)]
```python
def _slot_update_selection(self, index: int) -> None
```
Updates the data of the currently selected colour.

<u>Parameters:</u>
- _index_: The index of the new colour from a combobox or a selector dialog.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L707)]
```python
def _slot_apply(self) -> None
```
Emits the ID of the set colour to the caller, then closes the window.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L717)]
```python
def _slot_cancel(self) -> None
```
Closes the window without emitting a signal.

<br>

## class `ColourSelector(_ColourSelectorMixin, QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L723)]

A colour selector dialog.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L726)]
```python
def __init__(self, button_id: int = 0, default_colour: Colour = Colour(), widget_theme: ThemeParameters = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _button_id_: An ID for the button to which the instance corresponds. The default is 0.
- _default_colour_: The default colour the combobox icon should be set to. The default is white.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.

<br>

## class `ColourSelectorDW(_ColourSelectorMixin, QDockWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L741)]

A colour selector dock widget.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L744)]
```python
def __init__(self, button_id: int = 0, default_colour: Colour = Colour(), widget_theme: ThemeParameters = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _button_id_:  An ID for the button to which the instance corresponds. The default is 0.
- _default_colour_: The default colour the combobox icon should be set to. The default is white.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.

<br>

## class `_ColourScale(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L765)]

A widget that draws a 500px vertical/horizontal colour scale.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L768)]
```python
def __init__(self, colours: list[Colour] = None, steps: int = 0, horizontal: bool = False) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _colours_: The list of colours on which the scale is based. The default is None, resulting in a blank colour scale.
- _steps_: The number of steps of colours between two set colours. The default is 0, corresponding to an empty colour list.
- _horizontal_: A flag marking whether the scale is horizontal. The default is False (vertical scale).

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L793)]
```python
def update_scale(self, colours: list[Colour], steps: int) -> None
```
Sets new controls to update the scale.

<u>Parameters:</u>
- _colours_: The list of colours on which the scale is based.
- _steps_: The number of steps of colours between two set colours.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L805)]
```python
@classmethod
def _segment_calculator(cls, colours: tuple[Colour], steps: int) -> list[QColor]
```
Calculates the colours of a segment of the scale, which is between two set colours.

<u>Parameters:</u>
- _colours_: A pair of colours at the edges of the segment.
- _steps_: The number of steps of colours between two set colours.

<u>Returns:</u> A list of QColor objects representing the colours of the scale.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L818)]
```python
def _to_8_bit(value: int) -> int
```
Coerces a value to be between 0 and 255 and returns it as an integer. (Nested function inside `_segment_calculator()`.)

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L845)]
```python
def paintEvent(self, event: QPaintEvent) -> None
```
Draws the requested scale.

<u>Parameters:</u>
- _event_: The paint event that triggered the method.

<br>

## class `_ColourScaleCreatorMixin` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L885)]

A custom colour scale creator.

<u>Signals:</u>
- _colourScaleChanged_: A signal carrying the list of colours of the new scale.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L894)]
```python
def __init__(self, colours: list[Colour] = None, horizontal: bool = False, widget_theme: ThemeParameters = None, parent: QMainWindow = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _colours_: The list of colours to set for the scale. The default is None, resulting in a default white scale.
- _horizontal_: A flag marking whether a vertical (default) or horizontal scale should be used in the dialog.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.
- _parent_: The parent window to which the dock widget belongs. The default is None, for the dialog.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L923)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L989)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1003)]
```python
@property
def theme(self) -> ThemeParameters:
```
Returns the parameters of the theme set for this object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1009)]
```python
@theme.setter
def theme(self, new_theme: ThemeParameters) -> None
```
Sets a new set of parameters defining a theme to this object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1014)]
```python
def _slot_update_total_steps(self) -> None
```
Updates the label showing the total number of colour steps.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1025)]
```python
def _slot_add_colour(self) -> None
```
Adds a colour to the list widget and updates the label accordingly.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1030)]
```python
def catch_signal(button_id, colour) -> None
```
Catches the signal carrying the newly set colour. (Nested function inside `_slot_add_colour()`.)

<u>Parameters:</u>
- _button_id_: The caller button's ID, unused here.
- _colour_: The colour to add to the list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1048)]
```python
def _slot_remove_colour(self) -> None
```
Removes the selected colour from the list widget.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1054)]
```python
def _slot_update_scale(self) -> None
```
Sends the set colours to the scale widget for it to get updated.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1067)]
```python
def _slot_import_scale(self) -> None
```
Import a JSON file containing scale data.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1089)]
```python
def _slot_export_scale(self) -> None
```
Export the metadata and colour list of the scale to a JSON file.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1109)]
```python
def _slot_apply(self) -> None
```
Emits the calculated scale colours, then closes the window.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1119)]
```python
def _slot_cancel(self) -> None
```
Closes the window without emitting a signal.

<br>

## class `ColourScaleCreator(_ColourScaleCreatorMixin, QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1125)]

A colour selector dialog.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1128)]
```python
def __init__(self, colours: list[Colour] = None, horizontal: bool = False, widget_theme: ThemeParameters = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _colours_: The list of colours to set for the scale. The default is None, resulting in a default white scale.
- _horizontal_: A flag marking whether a vertical (default) or horizontal scale should be used in the dialog.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.

<br>

## class `ColourScaleCreatorDW(_ColourScaleCreatorMixin, QDockWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1143)]

A colour selector dock widget.

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1146)]
```python
def __init__(self, parent: QMainWindow, colours: list[Colour] = None, horizontal: bool = False, widget_theme: ThemeParameters = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _parent_: The parent window to which the dock widget belongs.
- _colours_: The list of colours to set for the scale. The default is None, resulting in a default white scale.
- _horizontal_: A flag marking whether a vertical (default) or horizontal scale should be used in the dialog.
- _widget_theme_: The theme used for the selector. The default is None, for when the theme module is not found.

<br>

## function `write_stub()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/colours.py#L1261)]

```python
def write_stub() -> None
```
Writes the stub file to the project directory if it doesn't exist already or if an external stub file directory is set it creates a new stub file there (and deletes the package's own) or overrides the existing one.