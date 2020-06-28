Before staring any further, lets make sure that we have basic understanding of web requests.

### HTTP (**HyperText Transfer Protocol**)
[HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) is protocol for exchanging data ([HyperText](https://en.wikipedia.org/wiki/Hypertext), images, videos) between server (here Rails) and the client (browser, Apps, IoT device etc). Normally client `request` for data from server which is sent as `response` by server.

Both request and response have `header` and `body` components. Header contains information like origin from where the request is sent, type of request, url etc. Body is information/data that has to be sent to client(for display) or server (to update the user data to Database).

When HTTP is used, the most common operations (HTTP methods) available are - 
1. `GET` to get existing resource/s
2. `POST` to add new resource/s
3. `PUT / PATCH` to modify resource data
4. `DELETE` to delete resource data

### URL (**Representational state transfer**)

### REST (**Representational state transfer**)
REST is [software architectural](https://en.wikipedia.org/wiki/Software_architecture "Software architecture")  style that defines a set of constraints to be used for creating [Web services](https://www.tutorialspoint.com/webservices/what_are_web_services.htm). Web services that conform to the REST architectural style, called `RESTful` Web services, provide interoperability between computer systems on the Internet. RESTful Web services allow the requesting systems to access and manipulate textual representations of Web resources by using a uniform and predefined set of stateless operations. Other kinds of Web services, such as [SOAP](https://en.wikipedia.org/wiki/SOAP "SOAP") Web services, expose their own arbitrary sets of operations.

Now we will see how this HTTP methods are defined in rails controller (say courses)  - 
1. `index` - GET all courses
2. `show` - GET one course
3. `new` - GET the page to create new course
4. `create` - POST the new course data to server
5. `edit` - GET the page to edit a course
7. `update` - PUT/PATCH to update the course data to server
8. `delete` - DELETE a course