# Reference: Public Elements

This repository currently exposes no JavaScript modules, functions, or classes. Publicly usable items are HTML elements identified by attributes and IDs.

## Forms
- `form.html` – main form with inputs described in the page docs. Submit and reset buttons are available.
  - Attributes and names discovered:
    - `#fName`, `name=fname`, `minlength=5`, `maxlength=12`, `required`, `placeholder="plz enter first name"`
    - Last name input: `type=text`, `minlength=5`, `maxlength` (recommended over `max`), `required`
    - Age: `type=number`, `placeholder="input age"`
    - Email: `type=email`, `placeholder="input email"`
    - Date of joining: `type=date`
    - Password: `type=password`
    - Shirt size radios: `name=shirtSize`, ids: `Small`, `Medium`, `large` (only one should be checked)
    - Languages checkboxes: `name=lang`, ids: `english`, `kannada`, `hindi`
    - Color input: `type=color`
    - Payment select: `#PaymentOption`, `name=Payment`, options: empty, `gpay`, `phonepay`, `UPI`
    - Feedback textarea: `#cmts`, `name=cmt`, `rows=18`, `cols=120`, `placeholder="plz enter your comments"`

## Embeds
- YouTube iframe on `index.html` and `aighnmnetspace.html`.

## Links
- External form submit to `https://www.space.com/` from the pages.

## Extensibility Points
- Add `id` attributes to elements you plan to manipulate via JavaScript in the future.
- Use `name` attributes consistently for forms to enable server-side processing.
