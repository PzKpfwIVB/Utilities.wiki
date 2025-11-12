# theme

***version: v1.1.8***

A module for setting a pre-defined theme to Qt objects.

<br>

## object `WidgetTheme` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L27)]

Singleton object of the type `_WidgetTheme`, containing the types defined in the source JSON file.

<br>

## function `get_theme_types()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L31)]

```python
def get_theme_types(fetch_data: bool = False) -> list[str | ThemeParameters]
```
Returns the available themes.

<u>Parameters:</u>
- _fetch_data_: A flag requesting the ThemeParameters objects themselves. The default is False.

<br>

## dataclass `ThemeParameters` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L45)]

Dataclass for storing the palette parameter values to a given theme (to LIGHT, by default).

<u>Parameters:</u>
- `src_file`: Path to the source file containing theme data.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L67)]
```python
def __post_init__(self) -> None
```
Defines the default colours.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L80)]
```python
def write_json(self, destination: str) -> None
```
Writes the content to a JSON file.

<u>Parameters:</u>
- _destination_: Path where the file should be written to.

<br>

## class `_WidgetTheme(metaclass=Singleton)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L95)]

A class for Enum-like access to themes.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L98)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L104)]
```python
    def __getattr__(self, name: str) -> ThemeParameters
```
Handles an attribute access request. (It expects that at least one theme file exists!)

<u>Parameters:</u>
- _name_: The name of the requested theme.

<u>Returns:</u> A stored set of parameters of a theme.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L117)]
```python
def load_dict(self) -> None
```
Loads the content of theme JSONs into the internal dictionary.

<br>

## function `set_widget_theme()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L125)]

```python
def set_widget_theme(widget: QWidgetT, theme: ThemeParameters = None) -> None
```
Sets a QWidget's palette to values defined by the theme.

<u>Parameters:</u>
- _widget_: A widget whose palette is to be set to the requested theme.
- _theme_: The theme to set for the widget. The default is None, which makes the function try to read the set theme property of the widget.

<br>

## function `write_stub()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/theme.py#L153)]

```python
def write_stub() -> None
```
Writes the stub file to the project directory if it doesn't exist already or if an external stub file directory is set it creates a new stub file there (and deletes the package's own) or overrides the existing one.