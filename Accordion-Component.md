<html><head></head><body>
<p>The <strong>Accordion</strong> component organizes content into collapsible sections, enhancing usability and readability using Material-UI.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">import AccordionWithActions from "./AccordionWithActions";

function App() {
  return (
    &lt;div&gt;
      &lt;AccordionWithActions /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Material-UI Accordion</strong> for collapsible content sections.</p>
</li>
<li>
<p>Supports various styles, including <strong>arrows, custom icons, and disabled states</strong>.</p>
</li>
<li>
<p>Provides <strong>expand/collapse actions</strong> for better interaction.</p>
</li>
<li>
<p>Includes <strong>customized headers</strong> and <strong>expandable icons</strong>.</p>
</li>
<li>
<p>Allows custom styling using <strong>Material-UI’s sx prop</strong>.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;Accordion&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
expanded | boolean | false | Controls whether the accordion is expanded.
onChange | function | () => void | Handles expansion and collapse events.
sx | object | {} | Custom styles using Material-UI's sx prop.

</body></html>