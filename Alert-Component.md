<html><head></head><body>
<p>The <strong>Alert</strong> component displays different types of alerts (<strong>Success, Error, Info, and Warning</strong>) with a close button. Users can dismiss each alert individually.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">import AlertWithClose from "./AlertWithClose";

function App() {
  return (
    &lt;div&gt;
      &lt;AlertWithClose /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Displays four different types of alerts: <strong>Success, Error, Info, and Warning</strong>.</p>
</li>
<li>
<p>Each alert includes a <strong>title</strong> and <strong>description</strong>.</p>
</li>
<li>
<p>Clicking the <strong>close button</strong> hides the respective alert.</p>
</li>
<li>
<p>Uses <strong>Material UI’s Alert</strong> and <strong>IconButton</strong> components.</p>
</li>
</ul>
<h2>Alert Variants</h2>
<h3>Success Alert</h3>
<pre><code class="language-jsx">&lt;Alert severity="success"&gt;
  &lt;AlertTitle&gt;Success&lt;/AlertTitle&gt;
  This is a success alert!
&lt;/Alert&gt;
</code></pre>
<h3>Error Alert</h3>
<pre><code class="language-jsx">&lt;Alert severity="error"&gt;
  &lt;AlertTitle&gt;Error&lt;/AlertTitle&gt;
  This is an error alert!
&lt;/Alert&gt;
</code></pre>
<h3>Info Alert</h3>
<pre><code class="language-jsx">&lt;Alert severity="info"&gt;
  &lt;AlertTitle&gt;Info&lt;/AlertTitle&gt;
  This is an info alert!
&lt;/Alert&gt;
</code></pre>
<h3>Warning Alert</h3>
<pre><code class="language-jsx">&lt;Alert severity="warning"&gt;
  &lt;AlertTitle&gt;Warning&lt;/AlertTitle&gt;
  This is a warning alert!
&lt;/Alert&gt;
</code></pre>
<h2>API</h2>
<h3><code inline="">&lt;AlertWithClose&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
severity | string | "success" \| "error" \| "info" \| "warning" | Type of alert to display.
openSuccess | boolean | true | Controls visibility of the success alert.
openError | boolean | true | Controls visibility of the error alert.
openInfo | boolean | true | Controls visibility of the info alert.
openWarning | boolean | true | Controls visibility of the warning alert.
onClose | function | () => void | Callback function to close the alert.


</body></html>