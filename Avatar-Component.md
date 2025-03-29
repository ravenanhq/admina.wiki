<html><head></head><body>
<h2>Overview</h2>
<p>The <strong>Avatar</strong> component displays user profile images, grouped avatars, avatars with different shapes, sizes, status indicators, and tooltips using <strong>Material-UI</strong>.</p>
<h2>Usage</h2>
<h3>Importing the Avatar Component</h3>
<pre><code class="language-jsx">import Avatars from "./Avatars";

function App() {
  return (
    &lt;div&gt;
      &lt;Avatars /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Material-UI Avatar</strong> and <strong>AvatarGroup</strong> components.</p>
</li>
<li>
<p>Supports different avatar shapes (<strong>circle, square, rounded</strong>).</p>
</li>
<li>
<p>Allows <strong>grouped avatars</strong> with surplus count display.</p>
</li>
<li>
<p>Provides <strong>size variations</strong> for avatars.</p>
</li>
<li>
<p>Includes <strong>status indicators</strong> (online/offline).</p>
</li>
<li>
<p>Supports <strong>tooltips</strong> on avatars.</p>
</li>
<li>
<p>Enables <strong>hover effects</strong> for a pull-up avatar style.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;AvatarComponent&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
src | string | "" | Avatar image URL.
alt | string | "User" | Alternative text for the avatar.
size | string | "medium" | Size of the avatar (small, medium, large).
shape | string | "circle" | Shape of the avatar (circle, square, rounded).
status | string | "" | Status indicator (online, offline).
tooltip | string | "" | Text to display in the tooltip.

</body></html>