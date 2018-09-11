* Get the latest build [here](https://github.com/rapid7/r7insight_js/tree/master/product). You probably want to use __le.min.js__ in production.

* Include the library in your page:

```html
<html lang="en">
  <head>
    <title>your page</title>
    <script src="/js/le.min.js"></script>
    <script>
      // Set up le.js
      LE.init('YOUR-LOG-TOKEN', region: 'YOUR INSIGHTOPS REGION (e.g. us)');
    </script>
  </head>
  ...
```

* Log some events!

```html
...
<script>
  // log something
  LE.log("Hello, logger!");
</script>
```

* Check out the [API](https://github.com/rapid/r7insight_js/wiki/API) for more details.

Need a token? Start your [free trial](https://insight.rapid7.com/register) if you don't already have an account.