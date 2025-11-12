# progress_dialog

***version: v1.0.3***

A cancellable, optionally nested progress dialog, reporting on a compatible process ran by a QObject-subclass on a separate thread.

## class `_Threaded(QObject)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L23)]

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

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L50)]
```python
def __init__(self, nested=False) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _nested_: A flag marking whether the progress dialog should be nested. The default is False.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L66)]
```python
@property
def nested(self) -> bool
```
Returns whether the associated progress dialog is nested.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L72)]
```python
@Slot()
def _process(self) -> None
```
The slot connected to the start signal. Emits `sig_finished` when the process finishes.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L104)]
```python
@Slot()
def _cancel_process(self) -> None
```
The slot connected to the cancel signal. Needs the button press event to be processed beforehand.

<br>

## class `_ProgressMixin` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L113)]

A window reporting on the progress of a process running on a separate thread.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L119)]
```python
def __init__(self, worker, title, widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the window.
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L145)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L174)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L189)]
```python
@property
def theme(self) -> ThemeParameters
```
Returns the parameters of the theme set for this object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L195)]
```python
@theme.setter
def theme(self, new_theme: ThemeParameters) -> None
```
Sets a new set of parameters defining a theme to this object.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L200)]
```python
def _create_worker_thread(self) -> None
```
Creates a new thread and moves the worker there.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L208)]
```python
def _quit_thread(self) -> None
```
Closes the thread after the worker has finished.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L215)]
```python
def _cancel_process(self) -> None
```
Asks for confirmation to cancel the process.

<br>

## class `ProgressDialog(_ProgressMixin, QDialog)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L228)]

A dialog reporting on the progress of a process running on a separate thread.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L234)]
```python
def __init__(self, worker: QObject, title="Progress report", widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the dialog. The default is "Progress report".
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.

<br>

## class `ProgressDW(_ProgressMixin, QDockWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L248)]

A dock widget reporting on the progress of a process running on a separate thread.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/progress_dialog.py#L254)]
```python
def __init__(self, worker: QObject, title="Progress report", widget_theme=None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _worker_: A worker subclassing QObject, handling a process.
- _title_: The title to set for the dialog. The default is "Progress report".
- _widget_theme_: A widget theme from the 'theme' module. The default is None, for the Qt-default theme.