# ProWebView.RequestCallback&lt;F&gt;
`public abstract class RequestCallback<F>`

This is a globar callback for actions that requires a "permission" and any other option to be executed. 

### Methods

#### <a name="allow(F)">void allow(@Nullable F extra)</a>
Allow the action to be executed.

#### <a name="deny(F)">void deny(@Nullable F extra)</a>
Don't execute the action.