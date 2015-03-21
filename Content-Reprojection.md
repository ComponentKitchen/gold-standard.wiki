[Checklist](Home) &raquo; [Content](Home#Content)

# ✓ Content Reprojection

*Can you place a `<content>` element inside a component instance and have the component treat the reprojected content as if it were directly inside the component?*

Your component can find many more applications if the component itself can be incorporated into other components. This raises the prospect that your component will need to deal with *reprojected content*. That term refers to DOM elements which have been picked up by one component's `<content>` element, and then picked up a second (or third, etc.) time by another `<content>` element.

# Example

As a trivial example, suppose you have a component that can return the number of elements it's currently displaying

```
<polymer-element name="count-children">

  <template>
    <content></content>
  </template>
  
  <script>
  Polymer({
    get count() {
      return this.children.length;
    }
  });
  </script>
  
<polymer-element>
```

You envision this component of your being used directly in HTML like so:

```
<body>
  <count-children>
    <div>Child one</div>
    <div>Child two</div>
    <div>Child three</div>
  </count-children>
</body>
```

Now someone comes along who wants to develop a component that incorporates your child-counting component. They use your component *inside their component* to count both some stock child elements, plus any content put inside their component.

```
<polymer-element name="count-children-plus"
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
<polymer-element>
```

Now they use it so:

```
<body>
  <red-and-bold>I'm red and bold</red-and-bold>
</body>
```

This text, "I'm red and bold", will be *projected* (picked up) by the `<content>` element inside `<red-and-bold>`. Because that `<content>` element sits inside of an instance of `<make-stuff-red>`, the text will then be *reprojected* to the `<content>` element inside of `<make-stuff-red>`. The result will be text that is both red and bold.

# Handling content reprojection

For simple components like the examples above, the `<content>` element will automatically take care of handling reprojected content. However, if your component wants to do any processing of its child elements, it will need to account for the possibility that a child element could itself be a `<content>` element that will pick up reprojected content.

Suppose your component wants to count