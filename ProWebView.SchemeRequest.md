# ProWebView.SchemeRequest
`public interface SchemeRequest`

Use this interface to handle custom HTTP shemes.

### Methods

#### <a name="onSchemeRequested(ProWebView,String)">boolean onSchemeRequested(ProWebView view, String url)</a>
Called when an url that uses the sceme is being loaded.

##### Parameters

* view: the ProWebView that called the event
* url: the url

##### Must return

* a boolean indicating if the sheme was handled correctly