# Themis
Themis represents a set of tools for managing and enforcing security policies along with framework to create such tools:
- **[pdp](https://github.com/infobloxopen/themis/wiki/Policy-Decision-Point)** - Policy Decision Point (core component of Themis);
- **[pdpserver](https://github.com/infobloxopen/themis/wiki/PDPServer)** - standalone application server which runs PDP;
- **proto**, **pdp-service**, **pdp-control** - gRPC protocol definitions and implementations;
- **pep** - golang client package for "service" protocol (Policy Enforcement Point or PEP);
- **pepcli** - CLI application which implements simple PEP and performance measurement tool for PDP server;
- **pdpctr-client** - golang client package for "control" protocol (Policy Administration Point or PAP);
- **papcli** - CLI application which implements simple PAP;
- **development tools:**
  - **jparser** - set of helpers to create JSON stream parser;
  - **egen** - error processing code generator.

Themis design is inspired by eXtensible Access Control Markup Language (XACML) **[XACML-V3.0]**.

# Programmer's Guide
[The guide](https://github.com/infobloxopen/themis/wiki/Programmer's-Guide) introduces to the general architecture of Themis codebase and describes how to extend it with new features.