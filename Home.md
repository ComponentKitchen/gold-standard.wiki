# The "Gold Standard" Checklist for Web Components

This is a working draft of a checklist to define a "gold standard" for web components that aspire to be as predictable, flexible, reliable, and useful as the standard HTML elements. The fundamental premise of this list is that it should not only be possible to attain that standard; people creating web components for general consumption should aim to meet that standard.

This list attempts to enumerate criteria for a component to meet that gold standard. This is currently just an early rough draft, and is not *quite* ready for comments or issues. Soon!



## <a name="Loading"></a>Loading

✓ [[Expressed Dependencies]] — Does the component import or otherwise load all of its own dependencies?

✓ [[Load Order Independence]] — Can the component be loaded at any point? A component should avoid requiring that it be loaded at some particular point in the HTML source (“first”, “last”, etc.).



## <a name="Instantiation"></a>Instantiation

✓ [[Host Independence]] — Can the component be used inside a wide range of host element types? It’s rare to find a component that should only ever be used inside of a particular host. Even a `<li>` found outside its normal `<ul>` or `<ol>` context will still render as a list item. At a minimum, a component that finds itself inside an unexpected host type should avoid throwing exceptions. Keep in mind that components can be subclassed, so even a compatible host could have an unexpected tag. (See Subclassing, below.)

✓ [[Detached Instantiation]] — Can the component be instantiated without being part of the document?

✓ [[Detachment]] — If the component is detached, does it stop listening to page events, and generally suspend non-essential tasks?

✓ [[Reattachment]] — Can a detached component be added back to the page?

✓ [[Local effects only]] — Unless the explicit purpose of the component is to provide global effects — e.g., global keyboard handling — does the component limit its effects to itself (or a designated target element)?



## <a name="Accessibility"></a>Accessibility

✓ [[Focusable]] — If the component is interactive, can you navigate to the component with Tab and Shift+Tab? If the component has multiple focusable elements, is the observed tab order reasonable?

✓ [[Focus Order]] — If the component contains has multiple focusable elements of its own, can you tab through them in a reasonable order?

✓ [[Aggregate Focus]] — If all elements with the component are accessible with the keyboard, does the component present itself as a single focusable element? Example: A dropdown combo box has both a text input portion and a dropdown button. These are typically independently focusable elements, but in the context of a combo box, the overall combo box should be presented as the focusable element.

✓ [[Focus Visible]] — Can you easily see when the component has focus?

✓ [[Keyboard Support]] — Can you use the basic aspects of component exclusively with the keyboard?

✓ [[Keyboard Locality]] — By default, does the component only respond to keys pressed while the keyboard has focus? (Unless a component’s main purpose is to add global keyboard shortcuts, by default, a component shouldn’t automatically handle keys pressed while other elements have focus.)

✓ [[Labels]] — If the component has subelements that do not have visible text labels, do those subelements expose a text label via aria-label or aria-labelled by?

✓ [[ARIA Role]] — Does the component apply ARIA roles to its elements to ensure they are accessible?

✓ [[UI States]] — Does the component expose its UI states and properties through accessibility APIs?

✓ [[Sufficient Contrast]] — Is the component label/description/icon perceivable and usable for low vision users? (Use a color contrast checker.)

✓ [[Redundant Color]] — When the component uses color to communicate information (e.g., status), does it also provide the same information in another way (text)?

✓ [[High Contrast]] — Is the component is perceivable and usable when High Contrast Mode is enabled (e.g. Windows HC mode)?




## <a name="Content"></a>Content

✓ [[Plain Tag]] — Can you instantiate the component with just a plain tag, e.g., `<my-element>`, with no attributes, children, methods, event handlers, styles required? E.g., a component that wants to enumerate its children should cope with the case where it has no children.

✓ [[Children Visible]] — If the component is visible and given an initial set of children, are those children visible without any attributes, methods, event handlers, or styles required?

✓ [[Content Reprojection]] — Can you place a `<content>` element inside a component instance and have the component treat the reprojected content as if it were directly inside the component?

✓ [[Content Changes]] — Will the component respond to runtime changes in its content (including reprojected content)?

✓ [[Child Independence]] — Can the component be used with a wide range of child element types? It’s fine for a component to treat certain types of children specially (e.g., a `<select>` treats `<optgroup>` children differently than `<option>` children), but if a component treats all its children in the same general way, it’s preferable if children can be of any element type. Keep in mind that components can be subclassed, so avoid expressing an expectation that a child will always have a particular tag. (See Subclassing, below.)

✓ [[Auxiliary Content]] — Does the component permit the use of child elements that perform auxiliary functions? Such auxiliary content includes `<style>`, `<template>`, `<script>`, and `<link>` elements. [Need a complete list.] A component that wished to, for example, present a count of its visible children would want to avoid including auxiliary elements in its count.

✓ [[Back-End Independence]] — Can the component retrieve its content from a variety of a back-end services? Components that are hard-wired to a specific company or organization’s back-end can’t be considered general purpose.



## <a name="Styling"></a>Styling

✓ [[Presentable]] — If the component is instantiated with no explicit styling, is it reasonably attractive, such that someone could feel comfortable presenting it as is?

✓ [[Generic Styling]] — Generally speaking, is the component’s default appearance straightforward and subdued? Distinctive styling can make it hard to reuse a component in a wide range of applications.

✓ [[Informational Animation]] — Does the component’s default styling only use animation to communicate visually what is happening, rather than for purely artistic effects? Example: it may be appropriate for an expandable/collapsable component to use a simple animated transition to help the user understand that the expanded and collapsed states are two representations of the same thing.

✓ [[Default Font]] — By default, does the component use the inherited font face, size, style, and weight?

✓ [[Default Colors]] — By default, does the component make use of the inherited forecolor and backcolor?

✓ [[Restrained Color]] — In cases where the forecolor and backcolor are insufficient or inappropriate, does the component use default colors that are monochromatic, or otherwise restrained? (Also see “Redundant color” in Accessibility, above.)

✓ [[Size to Content]] — Does the component automatically size itself to contain its content by default?

✓ [[Default Size]] — If a component has no content, does it present itself at a reasonable default size?

✓ [[Stretch to Fit]] — If the component is stretched (e.g., with absolute positioning or CSS flex), do its elements appropriately stretch as well?

✓ [[Automatic Positioning]] — Does the component automatically calculate positions for its elements? E.g., a dropdown menu button shouldn’t require you to manually specify the button’s height to position the menu in the standard dropdown position below the button.

✓ [[Child Positioning]] — Does the component allow child elements to be positioned within it? This typically requires that the parent of a `<content>` element have an explicit CSS position (“relative” or “absolute”) so that child elements can be positioned correctly without requiring use of a ::shadow or /deep/ selector.

✓ [[Style Recalc]] — Can styles be applied to the element even after it’s been instantiated and attached? If not, and the component performs initial calculations based on its applied styles, does the component at least expose a method to do a recalc?

✓ [[Size Recalc]] — If the component manually positions any subelements according to its own size, does it appropriately recalc these positions when its own size changes?

✓ [[Responsive]] — Does the component scale well to standard mobile, tablet, and desktop screen sizes?



## <a name="API"></a>API

✓ [[Member Order Independence]] — Can you set or invoke the component’s attributes, properties, and methods in any order?

✓ [[Member Combinations]] — Can you generally use all the component’s attributes, properties, and methods in any combination? Having many cross-member restrictions (“Property foo can only be used if property bar is not set”) generally indicates poor factoring.

✓ [[Required Properties]] — [A component may reasonably require that a certain set of properties be set in order to perform its core function. E.g., a google-sheets element requires an API key. A component should at least cope (not crash) if required properties are missing. What’s a reasonable recommendation for how to act: display a console warning, or display a warning message in the component itself?]

✓ [[Exposed Methods]] — Can the host programmatically trigger all of the component’s key functionality through events, rather than relying on user interaction?

✓ [[Exposed Events]] — Does the component raise events for all key points in its use?

✓ [[Documented API]] — Does the component’s document its public API (e.g., through jsDoc comments in the component source code)?



## <a name="Performance"></a>Performance

✓ [[Computational Performance]] — Generally speaking, does the component perform its core functions reasonably quickly?

✓ [[Network Performance]] — If the component uses the network, does it do so efficiently?

✓ [[Render Performance]] — Is the component quick to get pixels on the screen when first loading and when updating?

✓ [[Vector Graphics]] — Where possible and appropriate, are the component’s graphics in a scalable vector form: e.g., Unicode glyph, SVG, Canvas?

✓ [[Progress Feedback]] — For long operations, does the component provide appropriate feedback?



## <a name="Localization"></a>Localization

✓ [[Localizable Strings]] — Can text presented by the component be replaced for use in other languages?

✓ [[Date+Time Format]] — If the component accepts or renders dates and/or times, can the date/time format be changed?

✓ [[Currency Format]] — If the component accepts or renders currency amounts, can the currency format be changed?

✓ [[Right-to-Left]] — Can the component be configured to flip its presentation for use in right-to-left languages like Arabic and Hebrew? [For these and many other localization questions, it’d be helpful to make recommendations for best practices.]



## <a name="Factoring"></a>Factoring

✓ [[Appropriate Base Class]] — If the component is a special case of another component, does it appropriately subclass from (or at least compose an instance of) that base class?

✓ [[Composition]] — Does the component appropriately delegate responsibilities to existing standard components when possible? That is, does it take advantage of existing implementations rather than reimplementing identical behavior?

✓ [[Subclassable]] — Is the component subclassable? E.g., does component logic take care to avoid assuming that the tag name for the component instance is the same as that of class defining the logic. (If a component `<foo-element>` has a method that assumes the tag name is always `<foo-element>`, that method will break in a subclass `<bar-element>`.)

✓ [[Overridable Methods]] — Does the component provide internal (in spirit, “protected”) methods for key functionality, such that a subclass can override those methods to refine their behavior?



## <a name="Development"></a>Development

✓ [[Purpose Statement]] — Does the component’s header comment begin with a short (ideally, single sentence) statement of the component’s purpose?

✓ [[Code Style Guide]] — Does the source code comply with a standard source code style guide (e.g., Google, jQuery)?

✓ [[Open License]] — If the component presents itself as open source, has it been assigned a standard form of a common open source license (Apache, BSD, MIT)?

✓ [[Relative Paths]] — Are all paths relative to required resources (images, etc.) relative to the component source?

✓ [[Clean Console]] — Does the component avoid writing to the debug console unless specifically requested to do so?
