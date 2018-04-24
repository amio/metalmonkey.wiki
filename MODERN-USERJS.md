To userscript authors, here's what I think a modern userjs should be:

- Published on **npm**
- Written in **es module** format
- Take advantage of **modern [web api][web-api]**

and here's why:

# npm holds the source of truth

- npm is good at js publishing
- npm has a reliable [security policy][npm-security-policy]
- and a cdn companion - unpkg.com

# ES modules

- Standard wins, rock n roll!

# Enter the age of every-green browser

Greasemonkey was born in 2005, even ealier than jQuery(2006), so is `GM.*` api, back in those days it serves a great help. But browsers nowadays are evolved vastly and rapidly, we should make use of that.

## Replacement for `GM.*` api

- Headers
  - Metadata Block
  - `GM.info`
- Resources
  - `GM.getResourceUrl` 
- Values
  - `GM.setValue`
  - `GM.getValue`
  - `GM.listValue`
  - `GM.deleteValue`
- Others
  - `GM.notification`
  - `GM.openInTab`
  - `GM.setClipboard`
  - `GM.xmlHttpRequest`

[npm-security-policy]: https://www.npmjs.com/policies/security
[web-api]: https://developer.mozilla.org/en-US/docs/Web/API
