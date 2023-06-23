# API for `Note`
This is for v0.2.0

## Instantiation
_Only empty notes can be created._  
A note may be created in two fashions:
1. by direct creation: 
`note = Note()`

2. via the creation of a non-note Item:
`definition = Definition()`  
here `definition.name` and `definition.content` are `Note` instances.
