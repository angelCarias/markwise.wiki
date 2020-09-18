The **Markwise** module is intended to work with standard Markdown, and as such, does not support extensions or addons by default.

**Markwise** uses "widgets" to construct and create Markdown files.

## Widgets
* **Widget**: The base class for all other widgets
* **Text**: Widget for writing styled text (supports bold, italic, and strikeout)
* **RawText**: Widget for writing non-styled, raw text
* **Heading (or Header)**: Widget for creating headers of level 1 to 6
* **Link**: Widget for creating custom hyperlinks
* **BlockQuote**: Widget for creating quotes
* **Mark**: Widget for creating an unordered list item
* **NumberMark**: Widget for creating an ordered list item
* **WidgetList**: Widget for creating lists from NumberMark or Mark
* **Indent**: Widget for an indented item
* **CodeBlock**: Widget for creating code blocks with custom syntax highlighting
* **Line**: Widget for creating lines
* **Image**: Widget for rendering images
* **HorizontalRuler**: Widget that acts as an alternative of **Line**