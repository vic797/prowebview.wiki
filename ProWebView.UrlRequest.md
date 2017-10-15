# ProWebView.UrlRequest
`public interface UrlRequest`

Used to handle any host that is in the black list. Also handles any SSL error.

### Methods

#### <a name="onBlockedUrlRequest(RequestCallback&lt;Boolean&gt;,String)">void onBlockedUrlRequest(RequestCallback&lt;Boolean&gt; callback, String url)</a>
Called when ProWebView is trying to load a host that is in the black list.

#### Parameters

* callback: if you call `RequestCallback<F>.allow(true)` the requested url will be remove from the black list
* url: the link that was requested

#### <a name="onSslErrorRequest(RequestCallback&lt;Void&gt;,SslError)">void onSslErrorRequest(RequestCallback&lt;Void&gt; callback, SslError error)</a>
Called when the SSL certificate of a web site is damaged.

##### Parameters

* callback: use `RequestCallback<F>.allow(null)` to continue the web site loading.
* error: the SSL error