[[cookies-attributes.jpeg|alt=Attributes Illustration With A Street Sign]]

When using the `set` method, the following attributes can be passed to be added to the cookie:

__<a name="type-cookieattributes">`CookieAttributes`</a>__: Used to generate the outbound cookie header.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">maxAge</td>
  <td><em>number</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Represents the milliseconds from <code>Date.now()</code> for expiry.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">expires</td>
  <td><em>!Date</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates the cookie's expiration date (expires at the end of session by default).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">path</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>/</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates the path of the cookie.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">domain</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates the domain of the cookie.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">secure</td>
  <td><em>boolean</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates whether the cookie is only to be sent over HTTPS (false by default for HTTP, true by default for HTTPS).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">httpOnly</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates whether the cookie is only to be sent over HTTP(S), and not made available to client JavaScript.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">sameSite</td>
  <td><em>(boolean | string)</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates whether the cookie is a "same site" cookie. This can be set to <code>'strict'</code>, <code>'lax'</code>, or <code>true</code> (which maps to <code>'strict'</code>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">overwrite</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Indicates whether to overwrite previously set cookies of the same name. If this is true, all cookies set during the same request with the same name (regardless of path or domain) are filtered out of the Set-Cookie header when setting this cookie.
  </td>
 </tr>
</table>

The `set` method additionally allows to pass the `secure` attribute to indicate that the cookie should be signed, but it is not part part of the attributes.