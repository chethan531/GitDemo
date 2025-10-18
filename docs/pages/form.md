# Page: form.html

## Purpose
Demonstrates HTML form controls and input validation attributes.

## Public Interface: Form Fields
- **First name** (`input#fName[type=text]`)
  - `minlength=5`, `maxlength=12`, `required`, `name=fname`, `placeholder="plz enter first name"`
- **Last name** (`input[type=text]`)
  - `minlength=5`, `max=12` (likely intended `maxlength`), `required`
- **Age** (`input[type=number]`)
  - `placeholder="input age"`
- **Email** (`input[type=email]`)
  - `placeholder="input email"`
- **Date of joining** (`input[type=date]`)
- **Password** (`input[type=password]`)
- **Shirt size** (radio group `name=shirtSize`)
  - Options: `Small`, `Medium`, `large`; all currently `checked`—should only have one checked
- **Known languages** (checkbox group `name=lang`)
  - Options: `English` (checked), `Kannada`, `hindi`
- **Color** (`input[type=color]`)
- **Payment method** (`select#PaymentOption[name=Payment]`)
  - Options: empty, `gpay`, `phonepay`, `UPI`
- **Feedback** (`textarea#cmts[name=cmt]`)
  - `rows=18`, `cols=120`, `placeholder="plz enter your comments"`
- **Buttons**
  - `input[type=reset]`, `input[type=submit]`

## Structure
```html
<form action="">
  <label for="fName">First name:</label>
  <input id="fName" type="text" minlength="5" maxlength="12" required placeholder="plz enter first name" name="fname" />
  ...
  <input type="reset" />
  <input type="submit" />
</form>
```

## Usage Instructions
- Ensure only one radio in the `shirtSize` group has `checked` by default.
- Consider changing `max` to `maxlength` on the last name field.
- Add `for`/`id` pairs consistently for accessible labeling.
- Use `name` attributes consistently for all controls to ensure data is submitted.

## Example: Fix radio defaults
```html
<input type="radio" name="shirtSize" id="Small" value="small" checked />
<label for="Small">Small Size</label>
<input type="radio" name="shirtSize" id="Medium" value="Medium" />
<label for="Medium">Medium Size</label>
<input type="radio" name="shirtSize" id="Large" value="large" />
<label for="Large">Large Size</label>
```
