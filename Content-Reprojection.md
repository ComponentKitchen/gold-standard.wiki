[Checklist](Home) &raquo; [Content](Home#Content)

# ✓ Content Reprojection

*Can you place a `<content>` element inside a component instance and have the component treat the reprojected content as if it were directly inside the component?*

Your component can find many more applications if the component itself can be incorporated into other components. This raises the prospect that your component will need to deal with *reprojected content*. That term refers to DOM elements which have been picked up by one component's `<content>` element, and then picked up a second (or third, etc.) time by another `<content>` element.

Example: As a trivial example, suppose you create a component that makes its content red:

```
<polymer-element name="make-stuff-red" noscript>
<template>

  <style>
  :host {
    color: red;
  }
  </style>
  
  <content></content>
  
</template>
</polymer-element>
```

You envision this component of your being used directly in HTML like so:

```
<body>
  <make-stuff-red>I'm red</make-stuff-red>
</body>
```

Now someone comes along who wants to develop a component that makes stuff red and bold. They see your component already takes care of making stuff red, so they decide to use your component *inside their component*:

```
<polymer-element name="red-and-bold" noscript>
<template>

  <style>
  :host {
    font-weight: bold;
  }
  </style>
  
  <make-stuff-red>
    <content></content>
  </make-stuff-red>
  
</template>
</polymer-element>
```

