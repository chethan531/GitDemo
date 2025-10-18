# Examples: Form Validation Patterns

## Text Input With Length Constraints
```html
<input
  type="text"
  minlength="5"
  maxlength="12"
  required
  placeholder="Enter value"
/>
```

## Radio Group With Single Default
```html
<input type="radio" name="size" id="sizeS" value="S" checked />
<label for="sizeS">Small</label>
<input type="radio" name="size" id="sizeM" value="M" />
<label for="sizeM">Medium</label>
<input type="radio" name="size" id="sizeL" value="L" />
<label for="sizeL">Large</label>
```

## Checkbox Group
```html
<input type="checkbox" name="lang" id="english" checked />
<label for="english">English</label>
<input type="checkbox" name="lang" id="kannada" />
<label for="kannada">Kannada</label>
<input type="checkbox" name="lang" id="hindi" />
<label for="hindi">Hindi</label>
```

## Email Field
```html
<input type="email" placeholder="name@example.com" required />
```

## Number Field With Range
```html
<input type="number" min="0" max="120" placeholder="Age" />
```
