# config

***version: v1.0.0***

A module for setting up constants for the package.

## function `theme_dir()`

```python
def theme_dir() -> str
```
Returns the currently set path to the directory containing themes.

<br>

## function `set_theme_dir()`

```python
def set_theme_dir(new_path: str) -> None
```
Sets a path to the theme directory enabling the use of the theme module and other reliant modules.

<u>Parameters:</u>
- _new_path_: The path to the directory containing themes.

<br>

## function `cfd_data_file_path()`

```python
def cfd_data_file_path() -> str
```
Returns the currently set path to the file containing the custom file dialog data.

<br>

## function `set_cfd_data_file_path()`

```python
def set_cfd_data_file_path(new_path: str) -> None
```
Sets a new path for the custom file dialog data file.

<u>Parameters:</u>
- _new_path_: The new path to set.

<br>

## funtion `use_theme()`
```python
def use_theme() -> bool
```
Returns the enabled state of the theme package.

<br>

## function `set_use_theme()`

```python
def set_use_theme(use: bool = True) -> None
```
Enables/disables the use of the theme package.

<u>Parameters:</u>
- _use_: The new state to set. The default is True.

<br>

## function `icon_file_path()`

```python
def icon_file_path() -> str
```
Returns the path for the icon file to be used in the dialogs.

<br>

## function `set_icon_file_path()`

```python
def set_icon_file_path(new_path: str = '') -> None
```
Sets the path for the icon file to be used in the dialogs.

<u>Parameters:</u>
- _new_path_: The new path to set for the windows. The default is an empty string, leading to the default icon.