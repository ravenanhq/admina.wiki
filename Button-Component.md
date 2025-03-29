<html><head></head><body>
<p>The <code inline="">ButtonComponent</code> provides a customizable button with support for different sizes, colors, variants, and additional elements like prefixes and suffixes.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">&lt;ButtonComponent
  name="Click Me"
  color="primary"
  size="medium"
  variant="contained"
  onClick={() =&gt; alert("Button clicked!")}
/&gt;
</code></pre>
<h2>Customization</h2>
<h3>Variants</h3>
<p>The button supports three variants:</p>
<pre><code class="language-jsx">&lt;ButtonComponent name="Text Button" variant="text" /&gt;
&lt;ButtonComponent name="Contained Button" variant="contained" /&gt;
&lt;ButtonComponent name="Outlined Button" variant="outlined" /&gt;
</code></pre>
<h3>Colors</h3>
<p>Available color options:</p>
<pre><code class="language-jsx">&lt;ButtonComponent name="Primary" color="primary" /&gt;
&lt;ButtonComponent name="Secondary" color="secondary" /&gt;
&lt;ButtonComponent name="Success" color="success" /&gt;
&lt;ButtonComponent name="Warning" color="warning" /&gt;
&lt;ButtonComponent name="Info" color="info" /&gt;
</code></pre>
<h3>Sizes</h3>
<p>You can adjust the button size:</p>
<pre><code class="language-jsx">&lt;ButtonComponent name="Small" size="small" /&gt;
&lt;ButtonComponent name="Medium" size="medium" /&gt;
&lt;ButtonComponent name="Large" size="large" /&gt;
</code></pre>
<h3>Prefix &amp; Suffix</h3>
<p>You can add icons or elements before and after the button text:</p>
<pre><code class="language-jsx">&lt;ButtonComponent
  name="Download"
  prefix={&lt;DownloadIcon /&gt;}
  suffix={&lt;ArrowForwardIcon /&gt;}
/&gt;
</code></pre>
<h2>Accessibility</h2>
<ul>
<li>
<p>Ensure the button has a meaningful label (<code inline="">name</code> prop).</p>
</li>
<li>
<p>Use <code inline="">disabled={true}</code> for non-interactive buttons when needed.</p>
</li>
</ul>
<h2>API</h2>

Prop | Type | Default | Description
-- | -- | -- | --
name | string | required | The text inside the button.
onClick | function | undefined | Click event handler.
disabled | boolean | false | Disables the button when set to true.
type | string | "button" | Button type (button, submit, reset).
style | object | {} | Custom CSS styles.
prefix | node | undefined | Element/icon to display before the button text.
suffix | node | undefined | Element/icon to display after the button text.
size | string | "medium" | Button size (small, medium, large).
color | string | "primary" | Button color (primary, secondary, etc.).
variant | string | "contained" | Button style (text, contained, outlined).
className | string | "" | Custom CSS class.

</body></html>