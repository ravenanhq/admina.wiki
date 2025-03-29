<html><head></head><body>
<p>The <strong>Search</strong> component provides an advanced search interface with fields for <strong>Title</strong>, <strong>Author</strong>, and <strong>Category</strong>, along with a search bar for filtering results.</p>
<h2>Customization</h2>
<h3>Styling</h3>
<p>You can customize the styling using the <code inline="">sx</code> prop:</p>
<pre><code class="language-jsx">&lt;TextField
  label="Title"
  variant="outlined"
  sx={{
    width: "100%",
    "&amp; .MuiFormLabel-root": {
      fontSize: "12px",
    },
    "&amp; .MuiInputBase-input": {
      fontSize: "14px",
      color: "#ADB5BD",
      paddingTop: "8px",
    },
  }}
/&gt;
</code></pre>
<h3>Search Input with Icon</h3>
<p>The search input includes an icon button for better user interaction:</p>
<pre><code class="language-jsx">&lt;TextField
  label="Search"
  variant="outlined"
  sx={{ width: "100%" }}
  InputProps={{
    endAdornment: (
      &lt;IconButton edge="end"&gt;
        &lt;SearchIcon /&gt;
      &lt;/IconButton&gt;
    ),
  }}
/&gt;
</code></pre>
<h2>Accessibility</h2>
<ul>
<li>
<p>Use proper labels to improve accessibility (<code inline="">label="Search"</code>).</p>
</li>
<li>
<p>Ensure color contrast is adequate for readability.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;EnhancedSearch&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
label | string | - | Defines the label for the search input field.
variant | string | "outlined" | Sets the variant of the TextField.
sx | object | - | Custom styles for the component.

</body></html>