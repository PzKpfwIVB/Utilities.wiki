# progress_dialog

***version: v1.0.2***

A cancellable, optionally nested progress dialog, reporting on a compatible process ran by a QObject-subclass on a separate thread.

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

<br>

## class `_Threaded(QObject)`

An example, progress dialog compatible class. Worker objects of simple (not nested) PDs do not need sub-signals.

<br>

<u>Signals:</u>
- _sig_new_process_unit_: A signal carrying a string identifier of the new main process unit.
- _sig_new_subprocess_unit_: A signal carrying a string identifier of the new subprocess unit.
- _sig_main_progress_: A signal carrying the progress (integer percentage) of the main process.
- _sig_sub_progress_: A signal carrying the progress (integer percentage) of the subprocess.
- _sig_finished_: The signal emitted when the process finishes.
- _sig_start_: The signal that starts the process execution.
- _sig_cancel_: A signal for external cancellation of the process execution.

<br>

```python
def __init__(self, nested=False) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _nested_: A flag marking whether the progress dialog should be nested. The default is False.

<br>

```python
@property
def nested(self) -> bool
```
Returns whether the associated progress dialog is nested.

<br>

```python
@Slot()
def _process(self) -> None
```
The slot connected to the start signal. Emits `sig_finished` when the process finishes.

<br>

```python
@Slot()
def _cancel_process(self) -> None
```
The slot connected to the cancel signal. Needs the button press event to be processed beforehand.

<br>

## class `_ProgressMixin`

A window reporting on the progress of a process running on a separate thread.

<br>

```python
def __init__(self, worker, title, widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the window.
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.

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
def theme(self) -> ThemeParameters
```
Returns the parameters of the theme set for this object.

<br>

```python
@theme.setter
def theme(self, new_theme: ThemeParameters) -> None
```
Sets a new set of parameters defining a theme to this object.

<br>

```python
def _create_worker_thread(self) -> None
```
Creates a new thread and moves the worker there.

<br>

```python
def _quit_thread(self) -> None
```
Closes the thread after the worker has finished.

<br>

```python
def _cancel_process(self) -> None
```
Asks for confirmation to cancel the process.

<br>

## class `ProgressDialog(_ProgressMixin, QDialog)`

A dialog reporting on the progress of a process running on a separate thread.

<br>

```python
def __init__(self, worker: QObject, title="Progress report", widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the dialog. The default is "Progress report".
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.

<br>

## class `ProgressDW(_ProgressMixin, QDockWidget)`

A dock widget reporting on the progress of a process running on a separate thread.

<br>

```python
def __init__(self, worker: QObject, title="Progress report", widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the dialog. The default is "Progress report".
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.