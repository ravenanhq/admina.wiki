<html><head></head><body>
<p>The <strong>Footer</strong> component provides different variations such as <strong>Dark</strong>, <strong>Light</strong>, <strong>Fixed</strong>, and <strong>Transparent</strong>, allowing customization based on layout requirements.</p>
<h2>Variants</h2>
<h3>Dark Footer</h3>
<p>A footer with a dark background for better contrast.</p>
<pre><code class="language-jsx">&lt;Box
  component="footer"
  sx={{
    backgroundColor: "#616060",
    color: "#fff",
    padding: "20px 0",
    marginTop: "auto",
  }}
&gt;
  &lt;Container maxWidth="md"&gt;
    &lt;Typography variant="subtitle2" align="center" sx={{ fontSize: "12px" }}&gt;
      &amp;copy; Copyright All rights reserved.
    &lt;/Typography&gt;
  &lt;/Container&gt;
&lt;/Box&gt;
</code></pre>
<h3>Light Footer</h3>
<p>A footer with a light background for a subtle appearance.</p>
<pre><code class="language-jsx">&lt;Box
  component="footer"
  sx={{
    backgroundColor: "#f8f9fa",
    color: "#000",
    padding: "20px 0",
    marginTop: "auto",
  }}
&gt;
  &lt;Container maxWidth="md"&gt;
    &lt;Typography variant="subtitle2" align="center" sx={{ fontSize: "12px" }}&gt;
      &amp;copy; Copyright All rights reserved.
    &lt;/Typography&gt;
  &lt;/Container&gt;
&lt;/Box&gt;
</code></pre>
<h3>Fixed Footer</h3>
<p>A footer that remains fixed at the bottom of the viewport.</p>
<pre><code class="language-jsx">&lt;Box
  component="footer"
  sx={{
    position: "fixed",
    bottom: 0,
    width: "100%",
    backgroundColor: "#616060",
    color: "#fff",
    padding: "10px 0",
  }}
&gt;
  &lt;Container maxWidth="md"&gt;
    &lt;Typography variant="subtitle2" align="center" sx={{ fontSize: "12px" }}&gt;
      &amp;copy; Copyright All rights reserved.
    &lt;/Typography&gt;
  &lt;/Container&gt;
&lt;/Box&gt;
</code></pre>
<h3>Transparent Footer</h3>
<p>A footer with a transparent background to blend with the page.</p>
<pre><code class="language-jsx">&lt;Box
  component="footer"
  sx={{
    backgroundColor: "transparent",
    color: "#000",
    padding: "20px 0",
    marginTop: "auto",
  }}
&gt;
  &lt;Container maxWidth="md"&gt;
    &lt;Typography variant="subtitle2" align="center" sx={{ fontSize: "12px" }}&gt;
      &amp;copy; Copyright All rights reserved.
    &lt;/Typography&gt;
  &lt;/Container&gt;
&lt;/Box&gt;
</code></pre>
<h2>Customization</h2>
<h3>Styling</h3>
<p>You can customize the styling using the <code inline="">sx</code> prop:</p>
<pre><code class="language-jsx">&lt;Box component="footer" sx={{ backgroundColor: "#222", color: "white" }} /&gt;
</code></pre>
<h3>Changing Text Alignment</h3>
<p>You can change the text alignment using the <code inline="">align</code> prop:</p>
<pre><code class="language-jsx">&lt;Typography align="left"&gt;Left Aligned Text&lt;/Typography&gt;
</code></pre>
<h2>Accessibility</h2>
<ul>
<li>
<p>Ensure text color provides enough contrast against the background.</p>
</li>
<li>
<p>Use semantic elements like <code inline="">&lt;footer&gt;</code> for better accessibility.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;Footer&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
backgroundColor | string | "#616060" | Sets the background color of the footer.
color | string | "#fff" | Defines the text color.
position | string | "static" | Determines if the footer is fixed or static.

</body></html>