<html><head></head><body>
<p>The Form components provide a structured way to collect user input with different layouts and styles. Supported form types include Vertical Basic Layout, Vertical Basic with Icon, Horizontal Basic Layout, and Basic Layout with Icon.</p>
<h2>Features</h2>
<ul>
<li>
<p>Uses Material-UI form elements for a modern and accessible design.</p>
</li>
<li>
<p>Supports validation for input fields with error handling.</p>
</li>
<li>
<p>Includes icons and labels for enhanced UI clarity.</p>
</li>
<li>
<p>Provides horizontal and vertical layouts to suit different designs.</p>
</li>
<li>
<p>Fully customizable with flexible styling options.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;FormComponent&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
fields | array | [] | Defines form input fields and their properties.
layout | string | "vertical" | Determines the form layout ("vertical" or "horizontal").
withIcons | boolean | false | Adds icons to input fields.
onSubmit | function | () => {} | Handles form submission logic.
validation | object | {} | Specifies validation rules for form fields.

</body></html>