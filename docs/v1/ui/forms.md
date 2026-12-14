# Validation

Color scheme: 
INVALIDATED = None
VALID = Greenish
INVALID = Reddish

## Newly loaded EMPTY form
This is a brand new form.
non validated and validation state is not shown.
So the state of the form is INVALIDATED
It just looks wierd if the form instantly shows all red fields

initial state: INVALIDATED
- All fields are are INVALIDATED

## Newly loaded DATA form
For editing a record a form is already prefilled with the existing data
Theoretically all should be valid fields, but over the course of an application data requirements can change
So there are 2 options, all fields are valid, or some are not valid.

- Valid fields are shown: INVALIDATED
- Invalid fields are RED

## Field change
Upon field change that field is validated and the state is shown
This will lead to only 1 field state change
to either VALID or INVALID

## Form submit
When the form is submitted, the entire form is validated and all field/form errors are shown.
This could lead to suddenly an entire red form.
