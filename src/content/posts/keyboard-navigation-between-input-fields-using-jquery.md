---
title: "Keyboard Navigation Between Input Fields Using jQuery"
pubDatetime: 2014-01-02T00:00:00+08:00
description: "通过扩展 jQuery 原型方法实现表单输入框之间的上/下方向键与 Enter 键焦点导航。"
tags:
  - "JavaScript"
  - "jQuery"
  - "Tech"
---

这里有一个 form 表单，表单里包含多个 `input fields`，使用 jQuery 可以简单的实现 keyboard navigation。 这意味着，如果用户光标定位在1st input field，然后按下『向下键』(down key)，光标应该跳转到下一个 input field。

为了实现这个功能，我们需要定义两个 Helper 方法，功能分别是找到下一个和上一个给定的 `element`：

```javascript file=dom_element_find.js
jQuery.fn.elementAfter = function(other) {
  for(i = 0; i < this.length - 1; i++) {
    if (this[i]() == other) {
      return jQuery(this[i + 1]());
    }
  }
};

jQuery.fn.elementBefore = function(other) {
  if (this.length > 0) {
    for(i = 1; i < this.length; i++) {
      if (this[i]() == other) {
        return jQuery(this[i - 1]());
      }
    }
  }
};
```

现在我们可以给 `input fields` 添加 `Keyboard Navigation` 功能了，我们需要添加下面一段 js 代码到 `jQuery(document).ready`

```javascript file=key_navigation.js
// Need dom_element_find.js
// https://gist.github.com/xuncheng/8219581
jQuery(document).ready(function(){
  $('input[type=text]()').bind('keyup', function(evt) {
    if (evt.keyCode == 40) {
      // down key
      var target = $('input[type=text]()').elementAfter(this)
      if (target) {
        target.focus();
      }
    } else if (evt.keyCode == 38) {
      // up key
      var target = $('input[type=text]()').elementBefore(this)
      if (target) {
        target.focus();
      }
    }
  });
});
```

现在，我们就可以使用键盘的上/下键来移动`form`表单的 `input fields` 了。

如果你还想在按下 `enter` 键，跳转到下一个 `input` field，很简单：

```javascript file=enter_navigation.js
// Need dom_element_find.js
// https://gist.github.com/xuncheng/8219581
$("input[type=text]").bind("keydown", function(event) {
  var target;
  if (event.keyCode === 13) {
    target = $("input[type=text]").elementAfter(this);
    if (target) {
      target.select().focus();
    }
    event.preventDefault(); // 禁用提交事件
    return false;
  }
});
```

## Footnotes
1. [http://andreas.haufler.info/2012/02/keyboard-navigation-between-input.html](http://andreas.haufler.info/2012/02/keyboard-navigation-between-input.html)
