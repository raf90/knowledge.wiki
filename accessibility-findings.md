
## Making hidden elements keyboard accessible.
[Sandbox example](https://codesandbox.io/s/hidden-elements-accessability-3j933)

Visibility didn't seem to work, an element that has `visibility: hidden` wasn't able to receive focus.
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <style>
      .hidden {
        opacity: 0;
      }
      .parent {
        width: 100px;
        height: 100px;
        background-color: red;
      }
      .parent:hover > .hidden {
        opacity: 1;
      }
      .parent:focus > .hidden {
        opacity: 1;
      }
      .hidden:focus { 
        opacity: 1;
      }
    </style>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Focus rings are awesome</title>
  </head>
  <body>
    <button>hey</button>
    <div class="parent" tabindex="0">
      <button class="hidden">Click Me!</button>
    </div>
  </body>
</html>
```