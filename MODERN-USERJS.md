# Modern Userjs

To userscript authors, here's what I thought a modern userjs should be:

- Published on npm
- Written in es module format
- Embrace modern browser api

and here's why:

# npm holds the source of truth

- npm is good at js publishing
- npm has a reliable [security policy][npm-security-policy]
- and a cdn companion - unpkg.com

For discoverability,
  - Prefix package name with `userjs-`
  - Add `userjs` to keywords property

# ES modules

- Rock n roll!

# You don't need `GM_*` api

Greasemonkey was born in 2005, even ealier than jQuery(2006), so is `GM_*` api, back in those days it was a great help. But browsers nowadays are evolved vastly, we should make use of that.

[npm-security-policy]: https://www.npmjs.com/policies/security
