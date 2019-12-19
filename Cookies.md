The default export of the package, _Cookies_ implements the constructor and the methods to get and set cookies.

__<a name="type-cookies">`Cookies`</a>__: The interface for Cookies: signed and unsigned cookies based on Keygrip.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (request: <a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event.">!http.IncomingMessage</a>, response: <a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event.">!http.ServerResponse</a>, options?: !CookiesOptions) => <a href="#type-cookies" title="The interface for Cookies: signed and unsigned cookies based on Keygrip.">Cookies</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Creates a new cookies object to handle cookies.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>keys</ins></td>
  <td><em><a href="Keygrip#type-keygrip" title="Signing and verifying data (such as cookies or URLs) through a rotating credential system.">!Keygrip</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The keys object constructed from passed keys (private, will be installed from options).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>secure</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Explicitly specifies if the connection is secure (private, will be installed from options).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>get</ins></td>
  <td><em>(name: string, opts?: { signed: boolean }) => (string | undefined)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   This extracts the cookie with the given name from the Cookie header in the request. If such a cookie exists, its value is returned. Otherwise, nothing is returned. <code>{ signed: true }</code> can optionally be passed as the second parameter options. In this case, a signature cookie (a cookie of same name ending with the .sig suffix appended) is fetched. If no such cookie exists, nothing is returned. If the signature cookie does exist, the provided Keygrip object is used to check whether the hash of cookie-name=cookie-value matches that of any registered key:
   <li>If the signature cookie hash matches the first key, the original cookie value is returned.</li>
   <li>If the signature cookie hash matches any other key, the original cookie value is returned AND an outbound header is set to update the signature cookie's value to the hash of the first key. This enables automatic freshening of signature cookies that have become stale due to key rotation.</li>
   <li>If the signature cookie hash does not match any key, nothing is returned, and an outbound header with an expired date is used to delete the cookie.</li>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>set</ins></td>
  <td><em>(name: string, value?: ?string, attributes?: <a href="#type-cookiesetoptions" title="How the cookie will be set.">!CookieSetOptions</a>) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   This sets the given cookie in the response and returns the current context to allow chaining. If the value is omitted, an outbound header with an expired date is used to delete the cookie.
  </td>
 </tr>
</table>

__<a name="type-cookiesetoptions">`CookieSetOptions`</a> extends <a href="Attributes#type-cookieattributes" title="Used to generate the outbound cookie header.">`CookieAttributes`</a>__: How the cookie will be set.


|  Name  |       Type       |                                                                                                                                                                          Description                                                                                                                                                                           | Default |
| ------ | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| signed | <em>boolean</em> | Indicating whether the cookie is to be signed. If this is true, another cookie of the same name with the .sig suffix appended will also be sent, with a 27-byte url-safe base64 SHA1 value representing the hash of cookie-name=cookie-value against the first Keygrip key. This signature key is used to detect tampering the next time a cookie is received. | `false` |