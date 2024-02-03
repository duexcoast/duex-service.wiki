# Auth Implemnetation

The authentication and authorization policies for this application have been 
outsourced from the application logic contained in the server and implemented 
via the Open Policy Agent platform-independent framework.

While our server handles the process of parsing, caching and processing JWT 
tokens, the actual authentication and authroization policies are contained in 
OPA Rego scripts. This allows us to have the auth logic contained in a 
centralized location, such that is accessible to multiple services throughout an 
organization.

## Authentication Flow

## Handling of Keys
