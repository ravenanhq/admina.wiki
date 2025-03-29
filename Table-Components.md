<html><head></head><body><h1>Table Components</h1>
<p>The Table components provide structured and customizable data representation with various styles and functionalities. Supported table types include Simple Table, Table with Hover Style, Striped Table, Expandable Table, Table with Search, and DataTable.</p>
<h2>Features</h2>
<ul>
<li>
<p>Uses Material-UI Table components for modern design.</p>
</li>
<li>
<p>Supports sorting, filtering, pagination, and row selection.</p>
</li>
<li>
<p>Includes striped, hover, and expandable row styles.</p>
</li>
<li>
<p>Provides search functionality for quick data lookup.</p>
</li>
<li>
<p>Customizable column widths, headers, and row styling.</p>
</li>
</ul>
<h2>API</h2>
<h3><code inline="">&lt;TableComponent&gt;</code></h3>

Prop | Type | Default | Description
-- | -- | -- | --
columns | array | [] | Defines table headers and data fields.
rows | array | [] | The data to be displayed in the table.
hover | boolean | false | Enables hover effect on rows.
striped | boolean | false | Applies alternating row background colors.
searchable | boolean | false | Enables a search bar for filtering data.
expandable | boolean | false | Allows rows to expand and show additional details.
pagination | boolean | true | Enables pagination controls.

</body></html>