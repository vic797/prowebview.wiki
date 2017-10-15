# ProWebViewControls

### Class information
`public class ProWebViewControls extends FrameLayout`

java.lang.Object

&#8618; android.view.View

&nbsp;&nbsp;&#8618; android.view.ViewGroup

&nbsp;&nbsp;&nbsp;&nbsp;&#8618; android.widget.FameLayout

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8618; vcm.github.webkit.proview.ProWebViewControls


This is a better-looking zoom and scroll controls for the ProWebView.

### Summary

#### XML Attributes
|Attribute|Format|Values|Function|
|---|---|---|---|
|controlMode|enum|the display mode|`setMode(ControlMode)`|
|hideTimeout|integer|-|`setTimeout(int)`|

#### Enums

|Enums||
|---|---|
|ControlMode|How to display the control|

#### Methods

|Methods||
|---|---|
|ControlMode|[getMode()](#getMode) Get the display mode|
|int|[getTimeout()](#getTimeout) Get the hide timeout|
|void|[hide()](#hide) Hide the control with a fade-out animation|
|boolean|[isVisible()](#isVisible) Is the control visible?|
|void|[show()](#show) Show the control with a fade-in animation|
|void|[setMode(ControlMode mode)](#setMode(ControlMode)) How to display the control|
|void|[setProWebView(@NonNull ProWebView webView)](setProWebView(ProWebView)) Connects the control to a ProWebView|
|void|[setTimeout(int timeout)](#setTimeout(int)) Set the hide timeout|
|void|[toggle()](#toggle) Toggle the control visibility with a fade animation|

### Public methods

#### <a name="getMode">getMode()</a>
Get the control's display mode.

##### Returns
Any of:

* `ControlMode.MODE_ZOOM`
* `ControlMode.MODE_NAVIGATION`
* `ControlMode.MODE_DUAL`

#### <a name="getTimeout">getTimeout()</a>
Get the hide timeout.

#### <a name="hide">hide()</a>
Hides the control from the layout with a fade-out animation.

#### <a name="isVisible">isVisible()</a>
Check if the control is actually visible.

#### <a name="show">show()</a>
Shows the control from the layout with a fade-in animation.

#### <a name="setMode(ControlMode)">setMode(ControlMode mode)</a>
Set the display mode of the control.

##### Parameters
Any of:

* `ControlMode.MODE_ZOOM`
* `ControlMode.MODE_NAVIGATION`
* `ControlMode.MODE_DUAL`

#### <a name="setProWebView(ProWebView)">setProWebView(@NonNull ProWebView webView)</a>
Connects the control to a ProWebView.

#### <a name="setTimeout(int)">setTimeout(int timeout)</a>
Sets the hide timeout.

##### Parameters

* timeout: time in milliseconds to keep the control visible

#### <a name="toggle">toggle()</a>
Toggle the control visibility with a fade animation

##### See

* [hide()](#hide)
* [isVisible()](#isVisible)
* [show()](#show)

