# widget_mix

***version: v1.0.0***

A module for a mix of custom widgets.

<br>

## class `WheelEventFilter(QObject)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L24)]

Event filter for blocking wheel events, install it on a target widget. The constructor needs a parent so the filter won't get garbage-collected. Needed as focusPolicy is ignored in PySide6 v6.6.2

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L31)]
```python
def eventFilter(self, watched: CustomWidgetT, event: QEvent) -> bool
```
Overridden event filter method.

<u>Parameters:</u>
- _watched_: The watched object.
- _event_: The caught event.

<br>

## class `WidgetListWidget(QWidget)` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L45)]

A widget that emulates a QListWidget for QWidgets. (Each contained widget is expected to inherit ListMixin.)

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L51)]
```python
def __init__(self, widgets: list = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _widgets_: The list of widgets to add to the list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L66)]
```python
def __getitem__(self, index: int) -> CustomWidgetT
```
Returns the widget from the requested index in the list.

<u>Parameters:</u>
- _index_: The index of the widget to return.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L74)]
```python
def __iter__(self) -> Iterator[CustomWidgetT]
```
Makes the object iterable, yielding the widgets of the list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L80)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L100)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L108)]
```python
@property
def widget_count(self) -> int
```
Returns the number of widgets in the list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L114)]
```python
@property
def selection(self) -> int
```
Returns the selection index or -1 if no widget is selected.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L123)]
```python
def _update_widget_names(self) -> None
```
Updates the widgets' objectName by their position in the list.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L129)]
```python
def list_handler(self, command: str, widget: CustomWidgetT = None) -> bool
```
Handles list operations (e.g. adding a widget to the list).

<u>Parameters:</u>
- _command_: 'a', 'r', 'u', 'd' for adding, removing, moving up or down a widget, respectively. To clear the list, use 'c'.
- _widget_: Optional parameter, the widget to be added to the list.

<u>Returns:</u> A success flag.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L169)]
```python
def _update_selection(self) -> None
```
Emulates the selection behaviour of a button group.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L177)]
```python
def _visual_update(self) -> None
```
Provides visual update to the list widget.

<br>

## class `ListMixin` [[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L191)]

Mixin class to make a QWidget compatible with the WidgetListWidget.
Expects the target widget to use the checkbox named `_chkSelection` (created here).
**Note:** remember to call `_setup_ui()` and `_setup_connections()` with `super()` in the subclass.

<u>Signals:</u>
- _selected_: A signal indicating that the course got selected.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L206)]
```python
def __init__(self) -> None
```
Initializer for the class.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L209)]
```python
def _setup_ui(self) -> None
```
Sets up the user interface: GUI objects and layouts.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L215)]
```python
def _setup_connections(self) -> None
```
Sets up the connections of the GUI objects.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L220)]
```python
def _slot_selected(self) -> None
```
Emits the selection signal.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L226)]
```python
@property
def is_selected(self) -> bool
```
Returns the selection state of the selection checkbox.

<br>

[[src](https://github.com/PzKpfwIVB/Utilities/blob/b41f7d710e8aae38022e1f5a0c1d9bfd3166ca0c/src/utils_qt_mk/widget_mix.py#L231)]
```python
def deselect(self) -> None
```
Deselects the widgets while blocking the corresponding signal.