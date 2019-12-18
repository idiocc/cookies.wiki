Keygrip is a tool to encrypt sessions using a set of keys. This module already comes with [_Keygrip_](https://www.npmjs.com/package/keygrip) built in. This is because they are meant to be used together, so they were optimised together as well.

> _In cookies, there is no need to use instantiate Keygrip manually, when the keys can just be passed, i.e., if the keys are array, the `new Keygrip(array)` will be called by the constructor._

__<a name="type-keygrip">`Keygrip`</a>__: Signing and verifying data (such as cookies or URLs) through a rotating credential system.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (keys: !Array&lt;string&gt;, algorithm?: string, encoding?: string) => <a href="#type-keygrip" title="Signing and verifying data (such as cookies or URLs) through a rotating credential system.">Keygrip</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Creates a new Keygrip instance. Default algorithm is <code>sha1</code> and default encoding is <code>base64</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>sign</ins></td>
  <td><em>(data: *) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   This creates a SHA1 HMAC based on the <em>first</em> key in the keylist, and outputs it as a 27-byte url-safe base64 digest (base64 without padding, replacing <code>+</code> with <code>-</code> and <code>/</code> with <code>_</code>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>index</ins></td>
  <td><em>(data: *, digest: string) => number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   This loops through all of the keys currently in the keylist until the digest of the current key matches the given digest, at which point the current index is returned. If no key is matched, -1 is returned. The idea is that if the index returned is greater than <code>0</code>, the data should be re-signed to prevent premature credential invalidation, and enable better performance for subsequent challenges.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>verify</ins></td>
  <td><em>(data: *, digest: string) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   This uses <code>index</code> to return true if the digest matches any existing keys, and false otherwise.
  </td>
 </tr>
</table>

The API is exposed so that custom signing and validation algorithms can be implemented by extending the _Keygrip_ class.

<table>
<tr><th><a href="../blob/master/src/Keygrip.js">Keygrip Class</a></th></tr>
<tr><td>

```js
/**
 * @implements {_goa.Keygrip}
 */
export default class Keygrip {
  constructor(keys, algorithm = 'sha1', encoding = 'base64') {
    if (!keys || !(0 in keys)) {
      throw new Error('Keys must be provided.')
    }
    this.algorithm = algorithm
    this.encoding = encoding
    this.keys = keys
  }
  sign(data) {
    return sign(data, this.algorithm, this.keys[0], this.encoding)
  }
  verify(data, digest) {
    return this.index(data, digest) > -1
  }
  index(data, digest) {
    for (let i = 0, l = this.keys.length; i < l; i++) {
      const sig = sign(data, this.algorithm, this.keys[i], this.encoding)
      if (constantTimeCompare(digest, sig)) return i
    }

    return -1
  }
}
```
</td></tr>
<tr><td>The implementation provides the <em>sign</em>, <em>verify</em> and <em>index</em> methods. The <em>Keygrip</em> instances provide mechanisms to rotate credentials by modifying the <strong>keys</strong> array. Since cookies' encoding and decoding will be based on the keys, it's important to maintain them across server restarts, however when required, their rotation can be performed with <code>keylist.unshift("SEKRIT4"); keylist.pop()</code> without having to restart the server.</td></tr>
<tr><td>

```js
import { createHmac } from 'crypto'

export function sign(data, algorithm, key, encoding) {
  return createHmac(algorithm, key)
    .update(data).digest(encoding)
    .replace(/\/|\+|=/g, (x) => {
      return ({ '/': '_', '+': '-', '=': '' })[x]
    })
}
```
</td></tr>
<tr><td>The signing consists of generating a hash for the given object with an algorithm (default is <code>sha1</code>.)</td></tr>

<tr><td>

```js
// http://codahale.com/a-lesson-in-timing-attacks/
export const constantTimeCompare = function(val1, val2){
  if (val1 == null && val2 != null){
    return false
  } else if (val2 == null && val1 != null){
    return false
  } else if (val1 == null && val2 == null){
    return true
  }

  if (val1.length != val2.length){
    return false
  }

  var result = 0

  for (var i = 0; i < val1.length; i++) {
    result |= val1.charCodeAt(i) ^ val2.charCodeAt(i) //Don't short circuit
  }

  return result === 0
}
```
</td></tr>
<tr><td>The verification is performed by finding a key for which the given digest (hash) of data exists. The comparison is done in constant time to prevent attacks.</td></tr>

</table>

Original package:
[![npm version](https://badge.fury.io/js/keygrip.svg)](https://www.npmjs.com/package/keygrip)