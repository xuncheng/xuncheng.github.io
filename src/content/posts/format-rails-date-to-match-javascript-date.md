---
title: "Format Rails Date to Match JavaScript Date"
pubDatetime: 2015-02-09T00:00:00+08:00
description: "Format Ruby/Rails timestamps into ISO 8601 strings that Safari and JavaScript Date.parse handle reliably."
tags:
  - "Rails"
  - "JavaScript"
  - "Date"
  - "Tech"
canonicalURL: "https://gist.github.com/xuncheng/4825c141d03d5d2659b9"
---

When passing timestamps from Rails to JavaScript, Safari strictly requires ISO 8601 strings with explicit timezone offsets to parse dates reliably:

```ruby file=ruby_match_js_date.rb
# => "2007-11-19T08:37:48-06:00"
# Safari parses ISO 8601 timestamps in this format reliably
Time.now.strftime("%FT%T%:z")
```

> [!NOTE] Original Gist
> Originally saved as a GitHub Gist: [ruby_match_js_date.rb](https://gist.github.com/xuncheng/4825c141d03d5d2659b9)
