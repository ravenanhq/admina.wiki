The `Breadcrumbs` component helps users understand their location within a hierarchy and provides an easy way to navigate back.

## Customization

### Changing Separator
You can change the separator between items:
```jsx
<Breadcrumbs separator="›" aria-label="breadcrumb">
  <Link underline="hover" color="inherit" href="/">
    Home
  </Link>
  <Typography color="text.primary">Page</Typography>
</Breadcrumbs>
```

### Styling
You can customize the styling using the `sx` prop:
```jsx
<Breadcrumbs sx={{ color: "blue", fontSize: "14px" }}>
  <Link underline="hover" color="inherit" href="/">
    Home
  </Link>
  <Typography color="text.primary">Page</Typography>
</Breadcrumbs>
```

## Accessibility
- Use `aria-label="breadcrumb"` to ensure accessibility.
- Provide meaningful link text.

## API

| Prop         | Type   | Default | Description |
|-------------|--------|---------|-------------|
| `separator` | `node` | `/`     | Defines the separator between breadcrumb items. |
| `aria-label`| `string` | `-`   | Provides an accessible label. |

For more details, please refer to the [Material UI Breadcrumbs API](https://mui.com/components/breadcrumbs/).

