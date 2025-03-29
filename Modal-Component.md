<html><head></head><body>
<h2>Overview</h2>
<p>The <strong>Modal</strong> component displays various types of modals using <strong>Material-UI</strong>. It includes different modal styles such as <strong>basic modals, modals with tooltips and popovers, sign-up modals, and different sized modals</strong>.</p>
<h2>Usage</h2>
<h3>Importing the Modal Component</h3>
<pre><code class="language-jsx">import BasicModal from "./BasicModal";

function App() {
  return (
    &lt;div&gt;
      &lt;BasicModal /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Material-UI Modal, Box, and Card</strong> components.</p>
</li>
<li>
<p>Provides different modal sizes (<strong>small, large, extra-large, fullscreen</strong>).</p>
</li>
<li>
<p>Supports <strong>vertically centered</strong> modals.</p>
</li>
<li>
<p>Includes <strong>modals with scrolling content</strong>.</p>
</li>
<li>
<p>Provides <strong>modals with tooltips and popovers</strong>.</p>
</li>
<li>
<p>Supports <strong>toggle between multiple modals</strong>.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;ModalComponent&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
open | boolean | false | Controls the modal's visibility.
handleClose | function | () => {} | Function to close the modal.
size | string | "medium" | Size of the modal (small, large, xl, fullscreen).
centered | boolean | false | Aligns the modal vertically centered.
scrollable | boolean | false | Enables scrolling content inside the modal.


<h2>Types of Modals</h2>
<h3>1. Basic Modals</h3>
<ul>
<li>
<p>Simple modals for displaying information or collecting input.</p>
</li>
<li>
<p>Can include a <strong>title, body content, and action buttons</strong>.</p>
</li>
</ul>
<h3>2. Scrolling Content Modal</h3>
<ul>
<li>
<p>Enables <strong>scrolling within the modal</strong> when content exceeds the viewport height.</p>
</li>
<li>
<p>Useful for displaying <strong>long forms or detailed information</strong>.</p>
</li>
</ul>
<h3>3. Tooltip and Popover Modal</h3>
<ul>
<li>
<p>Includes interactive <strong>tooltips and popovers</strong> inside a modal.</p>
</li>
<li>
<p>Helps provide additional context or extra actions within the modal.</p>
</li>
</ul>
<h3>4. Sign-Up Modal</h3>
<ul>
<li>
<p>A structured modal for <strong>user registration or sign-up</strong>.</p>
</li>
<li>
<p>Contains <strong>input fields, validation messages, and action buttons</strong>.</p>
</li>
</ul>
<h3>5. Modal Sizes</h3>
<p>Supports multiple sizes:</p>
<ul>
<li>
<p><strong>Small (sm)</strong> - Compact modal for minimal content.</p>
</li>
<li>
<p><strong>Large (lg)</strong> - Spacious modal for more content.</p>
</li>
<li>
<p><strong>Extra-Large (xl)</strong> - Ideal for complex forms or detailed information.</p>
</li>
<li>
<p><strong>Fullscreen (fullscreen)</strong> - Covers the entire viewport for an immersive experience.</p>
</li>
</ul>
<h3>6. Centered Modal</h3>
<ul>
<li>
<p>Aligns the modal <strong>vertically at the center</strong> of the screen.</p>
</li>
<li>
<p>Helps improve <strong>visual balance for short content</strong>.</p>
</li>
</ul>
<h3>7. Toggle Between Modals</h3>
<ul>
<li>
<p>Allows <strong>switching between multiple modals</strong> dynamically.</p>
</li>
<li>
<p>Useful for <strong>multi-step processes</strong> or modal-based navigation.</p>
</li>
</ul>
</body></html>