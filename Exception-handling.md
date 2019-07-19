Every web application should be user-friendly, so decided to implement exception handling. After investigation decided to implement common approach to handle errors. Investigation summary:
* each microservice that has rest interface should not respond with spring-based error response;
* each microservice that catches general error (exception or fail response) should map it to microservice-local exception and http response (if necessary);
* project based error response should consist of error code, error message and error details;
* each microservice that respond with http error message have personal microservice number, i.e. core service - 1, rest service - 2;
* each microservice that responds with http error message should follow error code standard: 10{_microservice number_}{_http status code_}{_unique error number_}, e.g. 1014040, 1024001.
