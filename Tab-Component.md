<html><head></head><body>
<p>The <strong>Tab</strong> component displays tabs with icons using <strong>Material-UI</strong>. It includes three tabs: <strong>Edit, Delete, and Email</strong>, each with corresponding icons and content.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">import TabWithIcon from "./TabWithIcon";

function App() {
  return (
    &lt;div&gt;
      &lt;TabWithIcon /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Material-UI Tabs</strong> and <strong>Tab</strong> components.</p>
</li>
<li>
<p>Includes icons for each tab:</p>
<ul>
<li>
<p><strong>Edit</strong> (<em>ModeEditOutlineIcon</em>)</p>
</li>
<li>
<p><strong>Delete</strong> (<em>DeleteIcon</em>)</p>
</li>
<li>
<p><strong>Email</strong> (<em>EmailIcon</em>)</p>
</li>
</ul>
</li>
<li>
<p>Changes background color when a tab is selected.</p>
</li>
<li>
<p>Dynamically updates content based on the selected tab.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;TabWithIcon&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
tabValue | number | 0 | Stores the selected tab index.
onChange | function | () => void | Handles tab selection changes.


<h2>Accessibility</h2>
<ul>
<li>
<p>Uses <code inline="">iconPosition="start"</code> to ensure icons appear before text.</p>
</li>
<li>
<p>Includes <code inline="">aria-label</code> attributes for <strong>better screen reader support</strong>.</p>
</li>
<li>
<p>Uses <code inline="">textColor="primary"</code> and <code inline="">indicatorColor="primary"</code> for <strong>accessibility contrast</strong>.</p>
</li>
</ul></body></html>