# ProWebView.ProClient
`public static class ProClient`

This class is a client for ProWebView. Acts as a substitute for [WebChromeClient](https://developer.android.com/reference/android/webkit/WebChromeClient.html) and [WebViewClient](https://developer.android.com/reference/android/webkit/WebViewClient.html).

### Methods

#### <a name="onCustomViewStateChanged(ProWebView,View,boolean)">abstract void onCustomViewStateChanged(ProWebView webView, View customView, boolean showing)</a>
This method is called when a custom view becomes visible or invisible.

#### Parameters

* webView: the web view that called the event
* customView: the view that is changing its visibility
* showing: is true if the view is visible or false if the view is being destroyed

#### <a name="onDownloadStarted(ProWebView,String,String)">public void onDownloadStarted(ProWebView webView, String filename, String url)</a>
This method is called when a download starts.

#### Parameters

* webView: the web view that called the event
* filename: the name of the file
* url: the url that requested the download

#### <a name="onInformationReceived(ProWebView,String,String,Bitmap)">public void onInformationReceived(ProWebView webView, String url, String title, Bitmap favicon)</a>
This method is called when the web view loads the document or if the title of the document has changed

#### Parameters

* webView: the web view that called the event
* url: the document's url
* title: the document's title
* favicon: the document's favicon

#### <a name="onProgressChanged(ProWebView,int)">public void onProgressChanged(ProWebView webView, int progress)</a>
This method is called when the progress has changed

#### Parameters

* webView: the web view that called the event
* progress: the total progress (from 0 to 100)

#### <a name="onReceivedError(ProWebView,ProWebResourceRequest,ProWebResourceError)">public void onReceivedError(ProWebView webView, ProWebResourceRequest resourceRequest, ProWebResourceError webResourceError)</a>
This method is called when ProWebView captures any error.

#### Parameters

* webView: the web view that called the event
* resourceRequest: see [WebResourceRequest](https://developer.android.com/reference/android/webkit/WebResourceRequest.html).
* webResourceError: information about the error

#### <a name="onStateChanged(ProWebView)">onStateChanged(ProWebView webView)</a>
Is called when ProWebView begins and ends to load the web site.

#### Parameters

* webView: the web view that called the event

#### <a name="onWindowStateChanged(ProWebView,boolean)">onWindowStateChanged(ProWebView webView, boolean showing)</a>
Called when a new window is created or deleted.

#### Parameters

* webView: the web view that is being created
* showing: true if is a new window, false if is closing a window