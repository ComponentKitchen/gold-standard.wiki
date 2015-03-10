# The "Gold Standard" Checklist for Web Components

This is a working draft of a checklist to define a "gold standard" for web components that aspire to be as predictable, flexible, reliable, and useful as the standard HTML elements. The fundamental premise of this list is that it should not only be possible to attain that standard; people creating web components for general consumption should aim to meet that standard.

This list attempts to enumerate criteria for a component to meet that gold standard. This is currently just an early rough draft, and is not *quite* ready for comments or issues. Soon!

## <a name="Loading"></a>Loading
## <a name="Instantiation"></a>Instantiation

## <a name="Accessibility"></a>Accessibility

Item  | Description
:---- | -----------
[[Focusable]] | If the component is interactive, can you navigate to the component with Tab and Shift+Tab? If the component has multiple focusable elements, is the observed tab order reasonable?
Aggregate focus | If all elements with the component are accessible with the keyboard, does the component present itself as a single focusable element? Example: A dropdown combo box has both a text input portion and a dropdown button. These are typically independently focusable elements, but in the context of a combo box, the overall combo box should be presented as the focusable element.
[[Focus Visible]] | Can you easily see when the component has focus?
Keyboard support | Can you use the basic aspects of component exclusively with the keyboard?
Keyboard locality | By default, does the component only respond to keys pressed while the keyboard has focus? (Unless a component’s main purpose is to add global keyboard shortcuts, by default, a component shouldn’t automatically handle keys pressed while other elements have focus.)
Labels | If the component has subelements that do not have visible text labels, do those subelements expose a text label via aria-label or aria-labelled by?
ARIA role | Does the component apply ARIA roles to its elements to ensure they are accessible?
States and properties | Does the component expose its UI states and properties through accessibility APIs?
Sufficient contrast | Is the component label/description/icon perceivable and usable for low vision users? (Use a color contrast checker.)
Redundant color | When the component uses color to communicate information (e.g., status), does it also provide the same information in another way (text)?
High contrast mode | Is the component is perceivable and usable when High Contrast Mode is enabled (e.g. Windows HC mode)?

## <a name="Content"></a>Content
## <a name="Styling"></a>Styling
## <a name="API"></a>API
## <a name="Performance"></a>Performance
## <a name="Localization"></a>Localization
## <a name="Factoring"></a>Factoring
## <a name="Development"></a>Development
