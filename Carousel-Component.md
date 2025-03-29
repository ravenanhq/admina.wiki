<html><head></head><body>
<p>The <strong>Carousel</strong> component provides a flexible and interactive image slider built using <strong>Swiper.js</strong> and <strong>Material-UI</strong>. It supports various navigation styles, 3D effects, and autoplay features.</p>
<h2>Usage</h2>
<pre><code class="language-jsx">import Carousel from "./Carousel";

function App() {
  return (
    &lt;div&gt;
      &lt;Carousel /&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>Features</h2>
<ul>
<li>
<p>Uses <strong>Swiper.js</strong> for a smooth carousel experience.</p>
</li>
<li>
<p>Supports multiple navigation options, including <strong>arrows, pagination, and thumbnails</strong>.</p>
</li>
<li>
<p>Includes <strong>looping and autoplay</strong> features for a seamless transition.</p>
</li>
<li>
<p>Offers <strong>3D effects</strong> like <strong>Cube, Flip, CoverFlow, and Cards</strong>.</p>
</li>
<li>
<p>Customizable layouts, including <strong>vertical and nested carousels</strong>.</p>
</li>
<li>
<p>Supports <strong>mouse wheel control</strong> for navigation.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;Carousel&gt;</code> Props</h3>

Prop | Type | Default | Description
-- | -- | -- | --
loop | boolean | true | Enables continuous looping of slides.
navigation | boolean | false | Shows next/previous buttons for navigation.
pagination | boolean | false | Displays pagination dots below the carousel.
effect | string | "slide" | Determines the transition effect (e.g., "fade", "cube", "flip").
slidesPerView | number | 1 | Number of slides visible at a time.
autoplay | boolean | false | Enables automatic slide transitions.
</body></html>