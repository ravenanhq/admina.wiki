<html><head></head><body>
<p>The <strong>Pagination</strong> component provides various pagination styles for tables, lists, and custom navigation using <strong>Material-UI</strong>.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">import TableViewPagination from "./TableViewPagination";

function App() {
  return (
    &lt;div&gt;
      &lt;TableViewPagination /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Material-UI Pagination</strong> for intuitive navigation.</p>
</li>
<li>
<p>Supports different styles, including <strong>basic, rounded, square, and custom icons</strong>.</p>
</li>
<li>
<p>Provides <strong>size variations</strong> for better adaptability.</p>
</li>
<li>
<p>Includes <strong>table-specific pagination</strong> for structured data navigation.</p>
</li>
<li>
<p>Allows <strong>custom styling</strong> with Material-UI’s <code inline="">sx</code> prop.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;Pagination&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
count | number | 1 | Total number of pages.
page | number | 1 | The current active page.
onChange | function | () => void | Handles page change events.
shape | string | "circular" | Determines the shape of pagination ("rounded", "square").
size | string | "medium" | Sets the size ("small", "medium", "large").
variant | string | "text" | Defines the appearance ("outlined", "contained").

</body></html>