# Page: index.html

## Purpose
Landing page demonstrating basic HTML constructs: headings, images, paragraph text, list, table, embedded video, and a simple external link form.

## Public Elements
- Headings: `h2`, `h4`
- Image: external source with fixed dimensions
- Paragraph: general description
- List: unordered and ordered lists with planet facts
- Table: two-column table with average temperature rows for Mars and Venus
- Iframe: YouTube video embed
- Form: submit-only form linking to `https://www.space.com/`

## Structure
```html
<!DOCTYPE html>
<html lang="en">
  <head> ... </head>
  <body>
    <h2>Hellow World</h2>
    <h4>New facts about the world we live in</h4>
    <img src="https://..." height="400" width="400">
    <p> ... </p>
    <ul> ... </ul>
    <iframe src="https://www.youtube.com/embed/zkCKx3fpk4Q?..." allowfullscreen></iframe>
    <ol> ... </ol>
    <table> ... </table>
    <form action="https://www.space.com/">
      <input type="submit">
    </form>
  </body>
</html>
```

## Usage Instructions
- To change the video, replace the `src` on the `iframe` with a YouTube embed URL.
- To link the form to a different site, update the `action` attribute.
- To add more table rows, append additional `<tr>` elements in `<tbody>`.

## Example: Add a new planet row
```html
<tbody>
  <tr>
    <td>Jupiter</td>
    <td>-145 °C</td>
  </tr>
</tbody>
```
