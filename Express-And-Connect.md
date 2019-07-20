The middleware constructors are available for the express and connect frameworks.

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
  const lastVisit = req.cookies.get('LastVisit', { signed: true })

  // Set the cookie to a value
  res.cookies.set('LastVisit', new Date().toISOString(), { signed: true })

  if (!lastVisit) {
    res.setHeader('Content-Type', 'text/plain')
    res.end('Welcome, first time visitor!')
  } else {
    res.setHeader('Content-Type', 'text/plain')
    res.end('Welcome back! Nothing much changed since your last visit at ' + lastVisit + '.')
  }
})

const server = app.listen(0, async () => {
  const url = `http://localhost:${server.address().port}`
  console.log(url)
  let { body, headers } = await aqt(url)
  console.log(body, headers['set-cookie'].join('\n'))
  ;({ body } = await aqt(url, {
    headers: { Cookie: headers['set-cookie'] },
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
http://localhost:52303
Welcome, first time visitor! LastVisit=2019-07-19T23:33:17.021Z; path=/; httponly
LastVisit.sig=7ivYqjdJp5w9as0NmFKZZ8DCZ6c; path=/; httponly
Welcome back! Nothing much changed since your last visit at 2019-07-19T23:33:17.021Z.
```
</td></tr>
</table>

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/0.svg?sanitize=true"></a></p>