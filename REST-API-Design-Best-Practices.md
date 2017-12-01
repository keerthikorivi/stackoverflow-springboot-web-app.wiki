because simple!=easy

REST - Representational state transfer
cdn??
-> URI
-> HTTP HEADERS
-> content type
-> HATEOS
-> HTTP VERBS - COMMON ONES THAT ARE USED

REST is a particu

KISS - Keep It Simple Stupid
    -> Dont be creative
    -> Return proper error codes(do what developers expect)
    -> Return what is required no more or no less (for instance in an employees send point there is no need for his SSN, but his first and last name is required)
200 OK
201 Created
400 Bad Request
404 Not Found
401 UnAuthorized
403 Forbidden

reduce the number of requests when they are related just have a single request
Do the obvious
If you had to do something unsual then document them 

HTTP Verbs
GET - get
PUT - Update, send all the properties
POST - Create
DELETE - individual resources(Delete all! Not a good idea)
PATCH - basically like PUT but would update only few properties

Don't mutate data with GET
Resource Identification
Noun vs Verbs
Identifier be plural nouns
URI be like GET /employees
            GET /employees/1234

expand?

Considerations while doing GET
Sorting Filtering Paging
limit offset
colum indexed then its easy to filter
versioning?

GET /v1/customers
->Error Reporting
-> Return the array of errors and error code and doc to the error

Security
SSL /Encryption/ Authentication
free certificates -> Dont roll your own encryption
basic auth -> username, password
Oauth consumer facing API 
DTOS per request/per object
controllers should know where to do something but not how to do something

->Error handling and validation?
-> When HATEOS?
-> Versioning?
->Filter,sorting,pagination
-> Assume all data is bad and validate it
-> Security concerns sql injection etc
->OAUTH?
->separate validation from object
->Unit,Integration
-> Fluent Validation
-> Documentation -> Endpoints ,parameters,schema, Formatting(json ISO -861) etc, Gotcha/Errors

GOOD API
Controller -> Request -> Validator -> Handler/Service -> Back to controller
Google Mediatr

https://blog.philipphauer.de/restful-api-design-best-practices/ 
https://pages.apigee.com/rs/apigee/images/api-design-ebook-2012-03.pdf


https://www.youtube.com/watch?v=x0yNKU-tz1Y
https://stormpath.com/blog/linking-and-resource-expansion-rest-api-tips
https://www.youtube.com/watch?v=5WXYw4J4QOU
http://www.codingpedia.org/ama/tutorial-rest-api-design-and-implementation-in-java-with-jersey-and-spring/

https://github.com/rajagp/RESTDesign/blob/master/Practical%20RESTFul%20Webservices%20API%20Design-codemash2016.pdf
http://www.robertomarchetto.com/java_rest_api_best_practices_spring_boot
http://www.drdobbs.com/web-development/restful-web-services-a-tutorial/240169069
https://en.wikipedia.org/wiki/Full-text_search

Using UUID for id generation instead of incremental approach

https://www.youtube.com/watch?v=48azd2VqtP0


Define content type in the head3er

play around with this https://api.stackexchange.com/docs/tags#page=10&pagesize=10&order=desc&sort=popular&filter=default&site=stackoverflow&run=true

Partial Updates
GET can be partial or 
If modified since
star wars api
partial updates

http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api
https://pdfs.semanticscholar.org/c0d2/4da533bcfa10bd3ec914f0142de6ab511a34.pdf
https://api.stackexchange.com/docs
https://blog.octo.com/en/design-a-rest-api/
Field selection
https://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/
https://gigsterous.github.io/
https://www.youtube.com/watch?v=zbeMDM-zDNI
