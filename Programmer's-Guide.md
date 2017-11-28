It is an introduction to the general architecture of Themis codebase and describes how to extend it with new features.

# Extending Themis
The section describes how to extend Themis with custom features like types, functions, algorithms and selectors.

## Adding New Type
Themis provides a number of attribute types like **boolean**, **string** and so on. A type gathers information about possible attribute processing. The information is embedded in various places of PDP sourcecode. This section shows all the places which need modifications to add new type. **integer** type is used here as an example of new type.