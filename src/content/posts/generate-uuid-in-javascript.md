---
title: "Generate a UUID in JavaScript"
pubDatetime: 2015-09-09T00:00:00+08:00
description: "Compact JavaScript and CoffeeScript snippets for generating RFC 4122 v4 UUIDs on the client side."
tags:
  - "JavaScript"
  - "Tech"
canonicalURL: "https://gist.github.com/xuncheng/2354ea8656fac88d1f01"
---

A lightweight v4 UUID generator in JavaScript and CoffeeScript (originally from 2015, before `crypto.randomUUID()` became standard in modern runtimes):

```javascript file=uuid.js
// JavaScript Version
uuid = function () {
  return "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g, function (c) {
    var r = (Math.random() * 16) | 0,
      v = c == "x" ? r : (r & 0x3) | 0x8;
    return v.toString(16);
  });
};
```

```coffeescript file=uuid.coffee
# CoffeeScript Version
uuid = ->
  'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace /[xy]/g, (c) ->
    r = Math.random() * 16 | 0
    v = (if c is "x" then r else (r & 0x3 | 0x8))
    v.toString 16
```

> [!TIP] Modern Alternative
> In modern browsers and Node.js (v19+), prefer the built-in cryptographically secure [`crypto.randomUUID()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID).
>
> Original Gist: [generate a uuid in javascript](https://gist.github.com/xuncheng/2354ea8656fac88d1f01)
