Welcome to the WebApiBoilerPlate wiki!

# Api layer (host)
* Web Api secured with OAuth2 using a custom OAuth server with few tweaks. Each API route is secured by role based Auth.
* Automatically generated API documentation/help page which uses the Summary of each controller/class to generate the API documentation. It also features a TEST API button.
* Throttling to prevent DOS attacks to some extent
* Separate projects for Unit tests as well as Integration tests using NUnit runners.
* Unity Container for Dependency resolution. Each project register their dependencies individually.

# Business Service layer
* Middle layer that sits between the API layer and the Database access layer.
* All business logic needs to go in here
* Automapper used to map Database models to DTO (Data transfer) models
* Separate Unit tests project