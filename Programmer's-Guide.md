It is an introduction to the general architecture of Themis codebase and describes how to extend it with new features.

# Extending Themis
The section describes how to extend Themis with custom features like types, functions, algorithms and selectors.

## Adding New Type
Themis provides a number of attribute types like **boolean**, **string** and so on. A type gathers information about possible attribute processing. The information is embedded in various places of PDP sourcecode. This section shows all the places which need modifications to add new type. **integer** type is used here as an example of new type.

### Type Constants
First of all one need to add `Type*` constant and name of new type to attribute.go file:
```go
// Type* constants represent all data types PDP can work with.
const (
    ...
    // TypeInteger is integer data type.
    TypeInteger
    ...
)
...
// Type* collections bind type names and IDs.
var (
    // TypeNames is list of humanreadable type names. The order must be kept
    // in sync with Type* constants order.
    TypeNames = []string{
    ...
    "Integer",
    ...
    }
)
```

Position of name in `TypeNames` array should be the same as position of `Type*` constant. PDP automatically fills `TypeKeys` array with all lowercase versions of type names and `TypeIDs` map with mapping of the lowercase type identifiers to `Type*` constants.