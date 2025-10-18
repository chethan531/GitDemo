# Quickstart

This project currently contains static HTML pages. There are no programmatic APIs, but you can:

- Open `index.html` or `aighnmnetspace.html` in a browser to view content
- Open `form.html` to test form inputs and validation
- Extend pages by adding IDs and scripting as needed

## Run Locally
No build step is required.

```bash
# From repository root
xdg-open index.html  # or open aighnmnetspace.html
xdg-open form.html
```

## Extend With JavaScript (Example)
```html
<script>
  document.addEventListener('DOMContentLoaded', () => {
    const firstNameInput = document.getElementById('fName');
    if (!firstNameInput) return;

    firstNameInput.addEventListener('input', () => {
      if (firstNameInput.validity.tooShort) {
        firstNameInput.setCustomValidity('First name must be at least 5 characters.');
      } else {
        firstNameInput.setCustomValidity('');
      }
    });
  });
</script>
```
