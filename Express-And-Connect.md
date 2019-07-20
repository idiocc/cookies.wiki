The middleware constructors are available for the web frameworks.

```js
import { express, connect } from '@goa/cookies'
```

The `express` and `connect` methods can be used to create middleware for the _Express_ and _Connect_ servers.

<table>
<tr><th>Connect Example</th></tr>
<tr><td>

```js
import connect from 'connect'
import aqt from '@rqt/aqt'
import { express as cookies } from '@goa/cookies'

const app = connect()

app.use(cookies(['keyboard cat']))
app.use('/', (req, res) => {
  // Get a cookie
  const lastVisit = req.cookies.get('LastVisit', {
    signed: true })

  // Set the cookie to a value
  res.cookies.set('LastVisit', new Date().toISOString(), {
    signed: true })

  if (!lastVisit) {
    res.setHeader('Content-Type', 'text/plain')
    res.end('Hi, first time visitor!')
  } else {
    res.setHeader('Content-Type', 'text/plain')
    res.write('Welcome back!\n')
    res.end('Nothing much changed since your last visit at '
      + lastVisit + '.')
  }
})

const server = app.listen(0, async () => {
  const url = `http://localhost:${server.address().port}`
  console.log(url)
  let { body, headers: {
    'set-cookie': setCookie = [] } } = await aqt(url)
  console.log('Body: "%s", Cookies:\n%s',
    body, setCookie.join('\n'))
  ;({ body } = await aqt(url, {
    headers: { Cookie: setCookie },
  }))
  console.log(body)
  server.close()
})
```
</td></tr>
<tr><td align="center">
<em>The output</em>
</td></tr>
<tr><td>

```
http://localhost:56857
Body: "Hi, first time visitor!", Cookies:
LastVisit=2019-07-20T01:40:35.845Z; path=/; httponly
LastVisit.sig=F3fgChLZA32xT93PrG8sf4zjWwE; path=/; httponly
Welcome back!
Nothing much changed since your last visit at 2019-07-20T01:40:35.845Z.
```
</td></tr>
</table>

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/0.svg?sanitize=true"></a></p>