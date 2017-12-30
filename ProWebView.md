# ProWebView

### Class information
`public class ProWebView extends WebView implements DownloadListener, NestedScrollingChild`

java.lang.Object

&#8618; android.view.View

&nbsp;&nbsp;&#8618; android.view.ViewGroup

&nbsp;&nbsp;&nbsp;&nbsp;&#8618; android.widget.AbsoluteLayout

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8618; android.webkit.WebView 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8618; vcm.github.webkit.proview.ProWebView


ProWebView is another WebView for android with more functionality and without the hell of the WebClient and the WebChomeClient. With ProWebView you don't have to worry about asking permissions, file download, file upload, JS alerts and dialogs, links without protocols, cache managing and/or cookies managing. ProWebView also supports XML attributes, private mode, block ads and nested scrolling.

### Permissions
ProWebView requires the following permissions:

* `android.permission.INTERNET`: required by the `WebView`.
* `android.permission.READ_EXTERNAL_STORAGE` and `android.permission.WRITE_EXTERNAL_STORAGE`: required fo the download manager.
* `android.permission.ACCESS_FINE_LOCATION`: required if the location is enabled and the location mode is setted to `modeFine` or `modeBoth`.
* `android.permission.ACCESS_COARSE_LOCATION`: required if the location is enabled and the location mode is setted to `modeCoarse` or `modeBoth`.
* `android.permission.CAMERA`: **optional**. Required for JS camera API.
* `android.permission.RECORD_AUDIO`: **optional**. Required for JS microphone API
* `android.permission.ACCESS_NETWORK_STATE` and `android.network.ACCESS_WIFI_STATE`: **optional**. Used to get the current connection mode.

### Summary

#### XML Attributes
|Attribute|Format|Values|Function|
|---|---|---|---|
|nestedScrollingEnabled|boolean|-|`nestedScrollingEnabled(boolean)`|
|locationEnabled|boolean|-|`setGeolocationEnabled(boolean)`|
|blankHtml|string|-|`setAboutBlankHtml(String)`|
|home|string|-|`setHomeUrl(String)` or `setHomeUrl(Uri)`|
|defaultProtocol|string|-|`setDefaultProtocol(String)`|
|~~targetView~~|reference|View ID (removed on version 2.0)|`setTargetView(ViewGroup)`|
|privateMode|boolean|-|`privateModeActive(boolean)`|
|locationMode|enum|modeBoth - modeFine - modeCoarse|`setLocationMode(LocationMode)`|
|cookiesEnabled|boolean|-|`setCookiesEnabled(boolean)` and `setThirdPartyCookiesEnabled(boolean)`|
|cacheMode|enum|cacheElseNetwork - cacheDefault - cacheOnly - noCache|`setCacheMode(int)`|
|blockAds|boolean|-|`setBlockAds(boolean)`|

> **Note:** The attribute `locationMode` requires `android.permission.ACCESS_FINE_LOCATION` for `modeFine`, `android.permission.ACCESS_COARSE_LOCATION` for `modeCoarse` and both permissions for `modeBoth`. This attribute and its related method exist for a better permission system.

#### Classes

* Inherited from [android.webkit.WebView](https://developer.android.com/reference/android/webkit/WebView.html)
* Implemented from [android.webkit.DownloadListener](https://developer.android.com/reference/android/webkit/DownloadListener.html)
* Implemented from [android.support.v4.view.NestedScrollingChild](https://developer.android.com/reference/android/support/v4/view/NestedScrollingChild.html)

|Nested classes|Name||
|---|---|---|
|static class|`ProClient`|Provides a easy handling for WebViewClient and WebChromeClient events|
|interface|`SourceCodeCallback`|Callback for source code request|
|interface|`JsConsoleMessageListener`|Listener for console messages|
|interface|`SchemeRequest`|Event handler for HTTP schemes|
|interface|`PermissionCallback`|Callback for permission request|
|interface|`UrlRequest`|Listener for blacklisted host and SSL errors|
|interface|`PrintListener`|Listener for print jobs|
|abstract class|`RequestCallback<F>`|Callback for requests like geolocation and permissions|

#### Enums
|Enums||
|---|---|
|LocationMode|Used to ask for `android.permission.ACCESS_FINE_LOCATION` or `android.permission.ACCESS_COARSE_LOCATION` permissions|
|ConnectionMode|Used to detect the current connection mode|

#### Public methods

|Methods||
|---|---|
|void|[addHostToBlacklist(String host)](#addHostToBlacklist) Add host to the black list|
|void|[addSpecialScheme(String scheme, SchemeRequest request)](#addSpecialScheme) Add a event handler for a HTTP scheme|
|boolean|[areAdsBlocked()](#areAdsBlocked) Are the ad blocked enabled?|
|boolean|[areCookiesEnabled()](#areCookiesEnabled) Are the cookies enabled?|
|boolean|[areThirdPartyCookiesEnabled()](#areThirdPartyCookiesEnabled) For API 21. Are the third party cookies enabled?|
|void|[blockAds(boolean enabled)](#blockAds) Enable or disable the ad blocker|
|void|[clearCache()](#clearCache) Clear the browsing cache|
|void|[clearCookies()](#clearCookies) Clear the cookies|
|void|[clearDatabase()](#clearDatabase) Clear the web data base|
|void|[clearStorage()](#clearStorage) Clear the web storage|
|void|[clearStorage(String origin)](#clearStorage(String)) Clear the web storage from a origin|
|boolean|[cancelCodeRequest()](#cancelCodeRequest) Calcel the current active cource code request|
|void|[deleteData()](#deleteData) Delete all the navigation data. This method does not delete the application cache|
|String|[getAboutBlankHtml](#getAboutBlankHtml) Get the current HTML for `about:blank`|
|String&#91;&#93;|[getBackStackArray()](#getBackStackArray) Get the back stack. If the private mode is enabled this function will return null|
|List&lt;String&gt;|[getBackStack()](#getBackStack) Get the back stack. If the private mode is enabled this function will return null **Deprecated**|
|String&#91;&#93;|[getBlacklistedHostsArray()](#getBlacklistedHostsArray) Get the list of the blocked hosts|
|List&lt;String&gt;|[getBlacklistedHosts()](#getBlacklistedHosts) Get the list of the blocked hosts **Deprecated**|
|ConnectionMode|[getConnectionMode()](#getConnectionMode) Get the current connection mode|
|ConsoleMessage&#91;&#93;|[getConsoleMessagesArray()](#getConsoleMessagesArray) Get the list of the blocked hosts|
|List&lt;ConsoleMessage&gt;|[getConsoleMessages()](#getConsoleMessages) Get a list of all the console messages **Deprecated**|
|String|[getDefaultProtocol()](#getDefaultProtocol) Get the current default protocol|
|String&#91;&#93;|[getForwardStackArray()](#getForwardStackArray) Get the forward stack. If the private mode is enabled this function will return null|
|List&lt;String&gt;|[getForwardStack()](#getForwardStack) Get the forward stack. If the private mode is enabled this function will return null **Deprecated**|
|void|[goHome()](#goHome) Load the current home page. If the home page is null it will load `about:blank`
|String|[getHomeUrl()](#getHomeUrl) Get the current home page|
|LocationMode|[getLocationMode()](#getLocationMode) Get the current location mode|
|Bitmap|[getPreview(int width, int height)](#getPreview(int,int)) Builds a preview of the web view|
|void|[getSourceCode(@NonNull SourceCodeCallback callback)](#getSourceCode(SourceCodeCallback)) Get the source code of the current web site|
|boolean|[goTo(int steps)](#goTo(int)) A better implementation of `canGoBackOrForward(int steps)` and `goBackOrForward(int steps)`|
|boolean|[isBusy()](isBusy) Is the web view loading a web site?|
|boolean|[isGeolocationEnabled()](#isGeolocationEnabled) Is geolocation enabled?|
|boolean|[isNetworkAvailable()](#isNetworkAvailable) Is the connection available?|
|void|[loadHtml(String html)](#loadHtml(String)) Loads the HTML code|
|void|[loadHtml(String html, String baseUrl)](#loadHtml(String,String)) Loads the HTML code|
|void|[loadHtml(String html, String baseUrl, String historyUrl)](#loadHtml(String,String,String)) Loads the HTML code|
|void|[loadHtml(String html, String baseUrl, String historyUrl, String encoding)](#loadHtml(String,String,String,String)) Loads the HTML code|
|void|[loadMarkdown(String markdown)](#loadMarkdown(String)) Load a markdown string|
|void|[printWebView(@Nullable PrintListener listener)](#printWebView(PrintListener)) For API 19. Prints the web view content|
|void|[removeSpecialScheme(String scheme)](#removeSpecialScheme(String)) Remove the handler for the HTTP scheme|
|void|[setAboutBlankHtml(String html)](#setAboutBlankHtml(String)) Set a custom HTML for `about:blank`|
|void|[setActivity(Activity activity)](#setActivity(Activity)) Required for the permission system. Call only if you are using the ProWebView inside an Activity|
|void|[setCookiesEnabled(boolean enabled)](#setCookiesEnabled(boolean)) Enable or disable the cookies|
|void|[setDefaultProtocol(String protocol)](#setDefaultProtocol(String)) Set the default protocol|
|void|[setDesktopMode(boolean enabled)](#setDesktopMode(boolean)) Enable or disabled the desktop mode|
|void|[setFragment(Fragment fragment)](#setFragment(Fragment)) Required for the permission system. Call only if you are using the ProWebView inside a Fragment|
|void|[setGeolocationEnabled(boolean enabled)](#setGeolocationEnabled(boolean)) Enable or disable Geolocation.  **Use this method instead of `getSettings().setGeolocationEnabled(boolean enabled)`.**|
|void|[setHomeUrl(String url)](#setHomeUrl(String)) Set a home page|
|void|[setLocationMode(LocationMode mode)](#setLocationMode(LocationMode)) Set the location mode|
|void|[setPermissionCallback(@Nullable PermissionCallback callback)](#setPermissionCallback(PermissionCallback)) Set a permission callback|
|void|[setPrivateBrowsingEnabled(boolean active)](#setPrivateBrowsingEnabled(boolean)) Enable or disable the private browsing|
|void|[setProClient(ProClient proClient)](#setProClient(ProClient)) Set the listener to the web view|
|void|[setTargetView(ViewGroup target)](#setTargetView(ViewGroup)) Get the target view for the custom view. See [WebChromeClient.(View view, WebChromeClient.CustomViewCallback callback)](https://developer.android.com/reference/android/webkit/WebChromeClient.html#onShowCustomView(android.view.View,%20android.webkit.WebChromeClient.CustomViewCallback))|
|void|[setThirdPartyCookiesEnabled(boolean enabled)](#setThirdPartyCookiesEnabled(boolean)) For API 21. Enable or disable the third party cookies|
|void|[setUrlRequestListener(UrlRequest request)](#setUrlRequestListener(UrlRequest)) Set a listener for URL request|
|void|[showBlank()](#showBlank) Loads the HTML code for `about:blank` else it will show a blank page|
|boolean|[tryGoBack()](#tryGoBack) A better implementation of `canGoBack()` and `goBack()`|
|boolean|[tryGoForward()](#tryGoForward) A better implementation of `canGoForward()` and `goForward()`|

#### This methods must be called

> **Note:** This methods must be called in their homonyms in your Activity or Fragment.

|Method||
|---|---|
|void|`onActivityResult(int requestCode, int resultCode, Intent data)` **Important** Call this method on your Activity or in your Fragment|
|void|`onRestoreInstanceState(Bundle inState)` **Important** Call this method on your Activity or in your Fragment|
|void|`onRequestPermissionResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults)` **Important** Call this method on your Activity or in your Fragment|
|void|`onSavedInstanceState(Bundle outState)` **Important** Call this method on your Activity or in your Fragment|

#### Overriden methods from [android.webkit.WebView](https://developer.android.com/reference/android/webkit/WebView.html)
|Method|Reason|
|---|---|
|clearHistory()|Clear the history and the back and forward stacks|
|goBack()|Manage the back and forward stacks|
|goForward()|Manage the back and forward stacks|
|isPrivateBrowsingEna	bled()| Is the private mode active?|
|loadUrl(String url)|Load the links without protocol (Example: `google.com`) and handle the `about:blank`|
|loadUrl(String url, Map&lt;String, String&gt; additionalHttpHeaders)|Load the links without protocol (Example: `google.com`) and handle the `about:blank`|
|onPause()|To combine `WebView.onPause()` and `WebView.pauseTimers()`|
|onResume()|To combine `WebView.onResume()` and `WebView.resumeTimers()`|

> **Note:** both `setWebChromeClient(WebChromeClient webChromeClient)` and `setWebViewClient(WebViewClient client)` are marked as deprecated and they will throw a `UnsupportedOperationException` if you try to call them.

### Public methods
All the methods from [android.webkit.WebView](https://developer.android.com/reference/android/webkit/WebView.html).

#### <a name="addHostToBlacklist">addHostToBlacklist(String host)</a>
Adds a host to the black list. Any url from this host is not loaded. See [setUrlRequestListener(UrlRequest request)](#setUrlRequestListener).

##### Parameters
* host: Name os the host.

#### <a name="addSpecialScheme">addSpecialScheme(String scheme, SchemeRequest request)</a>
Set a custom hander for a HTTP sheme like `file` and what to do with that url.

##### Parameters
* scheme: custom scheme.
* request: a `ShemeRequest`. An action to do when an url with that scheme is loaded.

#### <a name="areAdsBlocked">areAdsBlocked()</a>
Check if the Ad Block is active.

##### Returns
* true if the Ad Blocker is active

#### <a name="areCookiesEnabled">areCookiesEnabled()</a>
Check if the cookies are enabled

##### Returns
* true if the cookies are enabled

#### <a name="areThirdPartyCookiesEnabled">areThirdPartyCookiesEnabled()</a>
**Api &gt;= 21**

Check if the third party cookies are enabled

##### Returns
* true if enabled

#### <a name="blockAds">blockAds(boolean enabled)</a>
Enable or disable the Ad Blocker

##### Parameters
* enabled: to enable or disable the Ad Blocker

#### <a name="clearCache">clearCache()</a>
This method clears the cache keeping the disk files. The same as calling `WebView.clearCache(false)`

#### <a name="clearCookies">clearCookies()</a>
Clear the cookies.

#### <a name="clearDatabase">clearDatabase()</a>
Clear the WebView's web data base.

#### <a name="clearStorage">clearStorage()</a>
Clear the WebView's storgare.

#### <a name="clearStorage(String)">clearStorage(String origin)</a>
Clear the WebView's storgare from a specific origin.

#### <a name="cancelCodeRequest">cancelCodeRequest()</a>
Stops the current code request if is active.

#### <a name="deleteData">deleteData()</a>
Clears all the browsing data.

##### See
* [clearCache()](#clearCache)
* [clearCookies()](#clearCookies)
* [clearDatabase()](#clearDatabase)
* [clearHistory()](https://developer.android.com/reference/android/webkit/WebView.html#clearHistory())
* [clearStorage()](#clearStorage)

#### <a name="getAboutBlankHtml">getAboutBlankHtml()</a>
ProWebView supports custom HTML code for `about:blank`. If you set any HTML string this method will return that code.

##### Returns
* a string with the HTML code for `about:blank`.

#### <a name="getBackStackArray">getBackStackArray()</a>
ProWebView manages its own back stack. This method gets all the previously visited web sites

##### Returns
* an array with the previously visited web sites

#### <a name="getBackStack">getBackStack()</a>
**Deprecated**
ProWebView manages its own back stack. This method gets all the previously visited web sites

##### Returns
* a read-only list with the previously visited web sites

#### <a name="getBlacklistedHostsArray">getBlacklistedHostsArray()</a>
ProWebView offers you the possibility to block any host. You can get a list of all the blocked hosts.

##### Returns
* an array with all the hosts that are blocked

#### <a name="getBlacklistedHosts">getBlacklistedHosts()</a>
**Deprecated**
ProWebView offers you the possibility to block any host. You can get a list of all the blocked hosts.

##### Returns
* a list with all the hosts that are blocked

#### <a name="getCacheMode">getCacheMode()</a>
Get the ProWebView's cache mode

##### See
* [WebSettings#setCacheMode(int)](https://developer.android.com/reference/android/webkit/WebSettings.html#setCacheMode(int))

##### Returns
Any of:

* `android.webkit.WebSettings.LOAD_CACHE_ELSE_NETWORK`
* `android.webkit.WebSettings.LOAD_CACHE_ONLY`
* `android.webkit.WebSettings.LOAD_DEFAULT`
* `android.webkit.WebSettings.LOAD_NO_CACHE`

#### <a name="getConnectionMode">getConnectionMode()</a>
Get the current connection mode. If you don't set `android.permission.ACCESS_NETWORK_STATE` and `android.network.ACCESS_WIFI_STATE` permissions this will return `ConnectionMode.CONNECTION_NONE`.

##### Returns
Any of:

* `ConnectionMode.CONNECTION_4G`: if connected to mobile data.
* `ConnectionMode.CONNECTION_WIFI`: if connected to a WiFi network.
* `ConnectionMode.CONNECTION_NONE`: if there is not connected or the permissions are missing.

#### <a name="getConsoleMessagesArray">getConsoleMessagesArray()</a>
Get a list of all the messages sended by JavaScript from the current web site.

##### Returns

* an array of [ConsoleMessage](https://developer.android.com/reference/android/webkit/ConsoleMessage.html)

#### <a name="getConsoleMessages">getConsoleMessages()</a>
**Deprecated**
Get a list of all the messages sended by JavaScript from the current web site.

##### Returns

* a read-only list of [ConsoleMessage](https://developer.android.com/reference/android/webkit/ConsoleMessage.html)

#### <a name="getDefaultProtocol">getDefaultProtocol()</a>
ProWebView supports urls without a protocol. The default HTTP protocol is `http`.

##### Returns

* the current HTTP protocol

#### <a name="getForwardStack">getForwardStack()</a>
ProWebView manages its own forward stack.

##### Returns

* a read-only list of all web sites visited after the current

#### <a name="goHome">goHome()</a>
Loads the "home" url.

##### See

* [getHomeUrl()](#getHomeUrl)
* [setHomeUrl(String url)](#setHomeUrl(String))

#### <a name="getHomeUrl">getHomeUrl()</a>
Get the current "home" url.

##### Returns

* a string with the "home" url

##### See

* [goHome()](#goHome)
* [setHomeUrl(String url)](#setHomeUrl(String))

#### <a name="getLocationMode">getLocationMode()</a>
Get the current location mode.

##### Returns
Any of:

* `LocationMode.MODE_FINE`
* `LocationMode.MODE_COARSE`
* `LocationMode.MODE_BOTH`

#### <a name="getPreview(int,int)">getPreview(int width, int height)</a>
Creates a Bitmap from the content of the current web site. Is like a substitute of [WebView#capturePicture()](https://developer.android.com/reference/android/webkit/WebView.html#capturePicture()).

**Note:** sometimes the bitmap may be white.

##### Parameters

* width: the preview width
* height: the height of the preview

##### Returns

* a preview of the web site

#### <a name="getSourceCode(SourceCodeCallback)">getSourceCode(@NonNull SourceCodeCallback callback)</a>
Get the source code of the current web site in an [AsyncTask](https://developer.android.com/reference/android/os/AsyncTask.html)

#### <a name="goTo(int)">goTo(int steps)</a>
A better implementation of [WebView#canGoBackOrForward(int steps)](https://developer.android.com/reference/android/webkit/WebView.html#canGoBackOrForward(int)) and [WebView#goBackOrForward(int steps)](https://developer.android.com/reference/android/webkit/WebView.html#goBackOrForward(int)).


##### Parameters

* steps: the coutnof steps back or forward

##### Returns

* true if [WebView#canGoBackOrForward(int steps)](https://developer.android.com/reference/android/webkit/WebView.html#canGoBackOrForward(int)) returns true

#### <a name="isBusy">isBusy()</a>
Check if the view is loading something.

##### Returns

* true if is loading something

#### <a name="isGeolocationEnabled">isGeolocationEnabled()</a>
Check if the location is enabled.

##### Returns

* true if enabled

#### <a name="isNetworkAvailable">isNetworkAvailable()</a>
Chec if the network is enabled. Only works if you put `android.permission.ACCESS_NETWORK_STATE` and `android.network.ACCESS_WIFI_STATE` permissions in the manifest.

##### Returns

* true if the connection is enabled and [getConnectionMode()](#getConnectionMode) is not `ConnectionMode.CONNECTION_NONE`

#### <a name="loadHtml(String)">loadHtml(String html)</a>
Loads and displays the provided HTML source text

##### Parameters

* html: the HTML source text to load

#### <a name="loadHtml(String,String)">loadHtml(String html, String baseUrl)</a>
Loads and displays the provided HTML source text

##### Parameters

* html: the HTML source text to load
* baseUrl: the URL to use as the page's base URL

#### <a name="loadHtml(String,String,String)">loadHtml(String html, String baseUrl, String historyUrl)</a>
Loads and displays the provided HTML source text

##### Parameters

* html: the HTML source text to load
* baseUrl: the URL to use as the page's base URL
* historyUrl: the URL to use for the page's history entry

#### <a name="loadHtml(String,String,String,String)">loadHtml(String html, String baseUrl, String historyUrl, String encoding)</a>
Loads and displays the provided HTML source text

##### Parameters

* html: the HTML source text to load
* baseUrl: the URL to use as the page's base URL
* historyUrl: the URL to use for the page's history entry
* encoding: the encoding or charset of the HTML source text

#### <a name="loadMarkdown(String)">loadMarkdown(String markdown)</a>
Loads and displays the provided Markdown text

#### <a name="printWebView(PrintListener)">printWebView(@Nullable PrintListener listener)</a>

**Api &gt;= 19**

This method is a wraper for ~~[WebView#createPrintDocumentAdapter()](https://developer.android.com/reference/android/webkit/WebView.html#createPrintDocumentAdapter())~~.

##### Parameters

* listener: a listener for the printer events

#### <a name="removeSpecialScheme(String)">removeSpecialScheme(String scheme)</a>
Removes a HTTP scheme from the handlers.

##### Parameters

* scheme: to remove

#### <a name="setAboutBlankHtml(String)">setAboutBlankHtml(String html)</a>

Set a HTML code to load in the `about:blank` page.

##### Parameters

* html: code to set

#### <a name="setActivity(Activity)">setActivity(Activity activity)</a>

Set the activity that will handle the permissions and the view's lifecycle.

##### Parameters

* activity: parent

#### <a name="setCookiesEnabled(boolean)">setCookiesEnabled(boolean enabled)</a>
Enable or disable the cookies

##### Parameters

* enabled: set the cookies enabled or disabled

#### <a name="setDefaultProtocol(String)">setDefaultProtocol(String protocol)</a>
Set the default protocol for urls without it.

##### Parameters

* protocol: wich protocol to use

#### <a name="setDesktopMode(boolean)">setDesktopMode(boolean enabled)</a>
Force to almost all the web sites to show ther desktop version. May not work if the web site is using media queries in their CSS files.

##### Parameters

* enabled: if true loads the desktop version

#### <a name="setFragment(Fragment)">setFragment(Fragment fragment)</a>
Same as [setActivity(Activity activity)](#setActivity(Activity))

Set the fragment that will handle the permissions and the view's lifecycle.

##### Parameters

* fragment: parent

#### <a name="setGeolocationEnabled(boolean)">setGeolocationEnabled(boolean enabled)</a>
Enable or disable Geolocation.

**Use this method instead of [WebView#getSettings().setGeolocationEnabled(boolean enabled)](https://developer.android.com/reference/android/webkit/WebSettings.html#setGeolocationEnabled(boolean)).**

##### Parameters

* enabled: true to enable geolocation

#### <a name="setHomeUrl(String)">setHomeUrl(String url)</a>
Set the "home" url

##### Parameters

* url: the "home" url

##### See

* [getHomeUrl()](#getHomeUrl)
* [goHome()](#getHomeUrl)

#### <a name="setLocationMode(LocationMode)">setLocationMode(LocationMode mode)</a>
Set the location mode. This is used to ask the correct permissions to the system.

##### Parameters

* mode: the location mode

#### <a name="setPermissionCallback(PermissionCallback)">setPermissionCallback(@Nullable PermissionCallback callback)</a>
Set a callback for the permissions manager. This is called when a web site asks for using the camera, the microphone or want access to the GPS.

##### Parameters

* callback: a PermissionCallback for the permission system

##### See

* [WebChromeClient#onGeolocationPermissionsShowPrompt (String origin, GeolocationPermissions.Callback callback)](https://developer.android.com/reference/android/webkit/WebChromeClient.html#onGeolocationPermissionsShowPrompt(java.lang.String,%20android.webkit.GeolocationPermissions.Callback))
* [onPermissionRequest (PermissionRequest request)](https://developer.android.com/reference/android/webkit/WebChromeClient.html#onPermissionRequest(android.webkit.PermissionRequest))

#### <a name="setPrivateBrowsingEnabled(boolean)">setPrivateBrowsingEnabled(boolean active)</a>
ProWebView can manage the private browsing by itself. This also revokes the `@Deprecated` annotation added on the Api 17 in [WebView (Context context, AttributeSet attrs, int defStyleAttr, boolean privateBrowsing)](https://developer.android.com/reference/android/webkit/WebView.html#WebView(android.content.Context,%20android.util.AttributeSet,%20int,%20boolean)) constructor which is active in ProWebView.

##### Parameters

* active: enable or disable the private browsing

#### <a name="setProClient(ProClient)">setProClient(ProClient proClient)</a>
This is basicaly an implementation of the [WebViewClient](https://developer.android.com/reference/android/webkit/WebViewClient.html) and the [WebChromeClient](https://developer.android.com/reference/android/webkit/WebChromeClient.html). This reduces the events from 10 methods in the WebViewClient and 17 methods in the WebChromeClient (including 2 `@Deprecated` methods) to 7 methods in the WebListener interface.

##### Parameters
* proClient: a ProClient that will handle the web events

#### <a name="setTargetView(ViewGroup)">setTargetView(ViewGroup target)</a>
Set a target view used for the full screen video in the [WebChromeClient.(View view, WebChromeClient.CustomViewCallback callback)](https://developer.android.com/reference/android/webkit/WebChromeClient.html#onShowCustomView(android.view.View,%20android.webkit.WebChromeClient.CustomViewCallback)) method.

##### Parameters

* target: Any [ViewGroup](https://developer.android.com/reference/android/view/ViewGroup.html)

#### <a name="setThirdPartyCookiesEnabled(boolean)">setThirdPartyCookiesEnabled(boolean enabled)</a>

**Api &gt;= 21**

Enable or disable the third party cookies

##### Parameters

* enabled

##### See 

* [CookieManager#setAcceptThirdPartyCookies(WebView,boolean)](https://developer.android.com/reference/android/webkit/CookieManager.html#setAcceptThirdPartyCookies(android.webkit.WebView,%20boolean))

#### <a name="setUrlRequestListener(UrlRequest)">setUrlRequestListener(UrlRequest request)</a>
This events are called when the user tries to load a host in black list or when the view handless a SSL error.

##### Parameters

* listener: a callback

#### <a name="showBlank">showBlank()</a>
Loads a blank page. If you set a blank HTML code for `about:blank` then that code will be loaded.

#### <a name="tryGoBack">tryGoBack()</a>
A better implementation of [WebView#canGoBack()](https://developer.android.com/reference/android/webkit/WebView.html#canGoBack()) and [WebView#goBack()](https://developer.android.com/reference/android/webkit/WebView.html#goBack())

##### Returns

* the same as [WebView#canGoBack()](https://developer.android.com/reference/android/webkit/WebView.html#canGoBack())

#### <a name="tryGoForward">tryGoForward()</a>
A better implementation of [WebView#canGoForward()](https://developer.android.com/reference/android/webkit/WebView.html#canGoForward()) and [WebView#goForward()](https://developer.android.com/reference/android/webkit/WebView.html#goForward())

* the same as [WebView#canGoForward()](https://developer.android.com/reference/android/webkit/WebView.html#canGoForward())

### Final notes

1. Some of the methods used in ProWebView were extracted from [AdvancedWebView](https://github.com/delight-im/Android-AdvancedWebView) like the `loadHtml` methods and the `setThirdPartyCookiesEnabled`.
2. ProWebView use [Strapdown.js](https://github.com/arturadib/strapdown) to load the markdown documents.