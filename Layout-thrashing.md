
http://wilsonpage.co.uk/preventing-layout-thrashing/
https://developers.google.com/web/fundamentals/performance/rendering/avoid-large-complex-layouts-and-layout-thrashing
***

![](https://github.com/raf90/knowledge/blob/master/Screen%20Shot%202020-01-26%20at%201.19.22%20PM.png)

> First the JavaScript runs, then style calculations, then layout. It is, however, possible to force a browser to perform layout earlier with JavaScript. It is called a **forced synchronous layout**.
[Google's layout thrashing article](https://developers.google.com/web/fundamentals/performance/rendering/avoid-large-complex-layouts-and-layout-thrashing)

Layout Thrashing occurs when JavaScript violently writes, then reads, from the DOM, multiple times causing document reflows.
```javascript
// Read`
var h1 = element1.clientHeight;

// Write (invalidates layout)
element1.style.height = (h1 * 2) + 'px';

// Read (triggers layout)
var h2 = element2.clientHeight;`

// Write (invalidates layout)`
element2.style.height = (h2 * 2) + 'px';

// Read (triggers layout)
var h3 = element3.clientHeight;

// Write (invalidates layout)
element3.style.height = (h3 * 2) + 'px';
```

When the DOM is written to, layout is 'invalidated', and at some point needs to be reflowed. The browser is lazy and wants to wait until the end of current operation (or frame) to perform this reflow.

### Although, if we ask for a geometric value back from the DOM before the current operation (or frame) is complete, we force the browser to perform layout early, this is known as 'forced synchonous layout', and it kills performance!

The side effects of layout thrashing on modern desktop browsers is not always obvious; but has severe consequences on low powered mobile devices.

# The solution

Because of this you should always batch your style reads and do them first (where the browser can use the previous frame’s layout values) and then do any writes. 

The browser will only perform forced synchonous layout calls when the DOM styling has been changed (in our javascript, since it runs first) AND then we try to read a layout property after (like offsetHeight, offsetWidth, getClientRect, etc) in our javascript.

If the app will require a lot of layout read/writes, https://www.npmjs.com/package/fastdom will handle batching them as `window.requestAnimationFrame` calls. 