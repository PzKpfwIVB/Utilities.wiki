# widget_mix

***version: v1.0.0***

A module for a mix of custom widgets.

<br>

## class `WheelEventFilter(QObject)`

Event filter for blocking wheel events, install it on a target widget. The constructor needs a parent so the filter won't get garbage-collected. Needed as focusPolicy is ignored in PySide6 v6.6.2

<br>

```python
def eventFilter(self, watched: CustomWidgetT, event: QEvent) -> bool
```
Overridden event filter method.

<u>Parameters:</u>
- _watched_: The watched object.
- _event_: The caught event.

<br>

## class `WidgetListWidget(QWidget)`

A widget that emulates a QListWidget for QWidgets. (Each contained widget is expected to inherit ListMixin.)

<br>

```python
def __init__(self, widgets: list = None) -> None
```
Initializer for the class.

<u>Parameters:</u>
- _widgets_: The list of widgets to add to the list.

<br>

```python
def __getitem__(self, index: int) -> CustomWidgetT
```
Returns the widget from the requested index in the list.

<u>Parameters:</u>
- _index_: The index of the widget to return.

<br>

```python
def __iter__(self) -> Iterator[CustomWidgetT]
```
Makes the object iterable, yielding the widgets of the list.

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
def widget_count(self) -> int
```
Returns the number of widgets in the list.

<br>

```python
@property
def selection(self) -> int
```
Returns the selection index or -1 if no widget is selected.

<br>

```python
def _update_widget_names(self) -> None
```
Updates the widgets' objectName by their position in the list.

<br>

```python
def list_handler(self, command: str, widget: CustomWidgetT = None) -> bool
```
Handles list operations (e.g. adding a widget to the list).

<u>Parameters:</u>
- _command_: 'a', 'r', 'u', 'd' for adding, removing, moving up or down a widget, respectively. To clear the list, use 'c'.
- _widget_: Optional parameter, the widget to be added to the list.

<u>Returns:</u> A success flag.

<br>

```python
def _update_selection(self) -> None
```
Emulates the selection behaviour of a button group.

<br>

```python
def _visual_update(self) -> None
```
Provides visual update to the list widget.

<br>

## class `ListMixin`

Mixin class to make a QWidget compatible with the WidgetListWidget. Expects the target widget to use the checkbox named `_chkSelection`.

<u>Signals:</u>
- _selected_: A signal indicating that the course got selected.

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
def _slot_selected(self) -> None
```
Emits the selection signal.

<br>

```python
@property
def is_selected(self) -> bool
```
Returns the selection state of the selection checkbox.

<br>

```python
def deselect(self) -> None
```
Deselects the widgets while blocking the corresponding signal.