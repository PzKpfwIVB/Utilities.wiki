# config

***version: v1.0.1***

A module for setting up constants for the package.

## function `stubs_dir()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L32)]

```python
def stubs_dir() -> None | str
```
Returns the currently set external directory for stub files or None if no such directory was set.

<br>

## function `set_stubs_dir()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L41)]

```python
def set_stubs_dir(new_path: str | None = None) -> None
```
Sets the path to an external directory for stub files.

Using an external directory allows easier manual editing/inspection of stub files (for tab-completion) and it removes the stub files from the package directory. The project-local directory should be marked as Sources Root and stub files should have identical paths as they would in the package directory. Set None to use the package directory. When using a project-local directory, the stub files should be created by calling `write_stub()` of the module.

<u>Parameters:</u>
- _new_path_: The path to the external directory to write stub files to. The default is None.

<br>


## function `theme_dir()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L61)]

```python
def theme_dir() -> str
```
Returns the currently set path to the directory containing themes.

<br>

## function `set_theme_dir()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L67)]

```python
def set_theme_dir(new_path: str) -> None
```
Sets a path to the theme directory enabling the use of the theme module and other reliant modules.

<u>Parameters:</u>
- _new_path_: The path to the directory containing themes.

<br>

## function `cfd_data_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L79)]

```python
def cfd_data_file_path() -> str
```
Returns the currently set path to the file containing the custom file dialog data.

<br>

## function `set_cfd_data_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L88)]

```python
def set_cfd_data_file_path(new_path: str) -> None
```
Sets a new path for the custom file dialog data file.

<u>Parameters:</u>
- _new_path_: The new path to set.

<br>

## funtion `mbt_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L98)]

```python
def mbt_file_path() -> str
```
Returns the currently set path to the file containing the messagebox types.

<br>

## function `set_mbt_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L106)]

```python
def set_mbt_file_path(new_path: str) -> None
```
Sets a new path for the messagebox types file.

<u>Parameters:</u>
- _new_path_: The new path to set.

<br>

## funtion `use_theme()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L116)]

```python
def use_theme() -> bool
```
Returns the enabled state of the theme package.

<br>

## function `set_use_theme()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L122)]

```python
def set_use_theme(use: bool = True) -> None
```
Enables/disables the use of the theme package.

<u>Parameters:</u>
- _use_: The new state to set. The default is True.

<br>

## function `icon_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L132)]

```python
def icon_file_path() -> str
```
Returns the path for the icon file to be used in the dialogs.

<br>

## function `set_icon_file_path()` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/config.py#L138)]

```python
def set_icon_file_path(new_path: str = '') -> None
```
Sets the path for the icon file to be used in the dialogs.

<u>Parameters:</u>
- _new_path_: The new path to set for the windows. The default is an empty string, leading to the default icon.