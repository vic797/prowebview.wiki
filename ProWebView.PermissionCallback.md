# ProWebView.PermissionCallback
`public interface PermissionCallback`

Use this interface to handle the permission request. Used to ask for the following permissions:

* `android.permission.ACCESS_FINE_LOCATION`
* `android.permission.ACCESS_COARSE_LOCATION`
* `android.permission.CAMERA`
* `android.permission.RECORD_AUDIO`

### Methods

#### <a name="onPermissionRequested(RequestCallback&lt;String[]&gt;,String[])">@RequiresApi(21) void onPermissionRequested(RequestCallback&lt;String[]&gt; callback, String[] permission)</a>
This method is called to ask for:

* `android.permission.CAMERA`
* `android.permission.RECORD_AUDIO`

Only is used on Api &gt;= 21

##### Parameters

* callback: to allow or deny the permissions
* permission: an array with the requested permissions

#### <a name="void onGeolocationPermission(RequestCallback&lt;Boolean&gt; callback)">void onGeolocationPermission(RequestCallback&lt;Boolean&gt; callback)</a>
Used to ask for the geolocation permissions. The permission `android.permission.ACCESS_FINE_LOCATION` is requested if you set the ProWebView's location mode to `LocationMode.MODE_FINE` or `LocationMode.MODE_BOTH`. The permission `android.permission.ACCESS_COARSE_LOCATION` is requested if you set the ProWebView's location mode to `LocationMode.MODE_COARSE` or `LocationMode.MODE_BOTH`.

##### Parameters

* callback: a `RequestCallback<F>` with a boolean parameter to remember the selection
