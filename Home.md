# API for `Note`
This is for v0.2.0

## Instantiation
### Empty Note
A note may be created in two fashions:
1. by direct creation: 
`note = Note()`

2. via the creation of a non-note Item:
`definition = Definition()`  
here `definition.name` and `definition.content` are `Note` instances.

### Note with single string initial content
