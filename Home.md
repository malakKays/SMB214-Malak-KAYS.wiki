#Web services
## Web services definition
According to the W3C definition (World Wide Web Consortium), a web service is a callable application via Internet ,by another application of another website, allowing the exchange of data so the calling application can integrate the results of the exchange to its own analysis.

so, they are services that are exposed to the internet for a programmatic access; they are online APIs that are callable through the network.

## Web services types
there are two types of web services: SOAP web services and REST web services
#SOAP web services
SOAP is the acronym for Simple Object Access Protocol.It is a messaging protocol that allows programs that run on disparate operating systems (such as Windows and Linux) to communicate, using Hypertext Transfer Protocol (HTTP) and its Extensible Markup Language (XML).

It specifies exactly how to encode an HTTP header and an XML file, so that a program in one computer can call a program in another computer and pass along information. It also specifies how the called program can return a response. 
Despite its frequent pairing with HTTP, SOAP supports other transport protocols as well.

it is a standard for encoding messages in XML that invoke functions in other applications.SOAP is analogous to Remote Procedure Calls (RPC), used in many technologies such as DCOM and CORBA, but eliminates some of the complexities of using these interfaces. 

It enables applications to call functions from other applications, running on any hardware platform, regardless of different operating systems or programming languages.

#REST web services definition
REST is the acronym for REpresentational State Transfer. It is not a protocol or format, unlike SOAP, HTTP, or CPR, but it is an architectural style, and an approach to communications that is often used in the development of Web services.

REST is inspired by the strong web architecture based on HTTP, but it is not only dependent on the web and can use protocols other than HTTP.

# REST utilization
REST is used in the development of the applications that are:
* **Resource Oriented Architecture (ROA)**
this is a style of software architecture and programming paradigm, for designing and developing software in the form of resources. These resources are software components: discrete pieces of code or data structures.


* **Data Oriented Architecture (DOA)**
they are software solutions for information and data management. The two primary functions of these systems are acquisition and presentation of information.
Information acquisition is typically performed using data entry forms or via interfacing with external data sources.

#REST API
Web services are purpose-built web servers that support the needs of a site or any other application. Client programs use application programming interfaces (APIs) to communicate with web services. Generally speaking, an API exposes a set of data and functions to facilitate interactions between computer programs and allow them to exchange information.

The REST architectural style is commonly applied to the design of APIs for modern web services. A Web API conforming to the REST architectural style is a REST API. Having a REST API makes a web service “RESTful.” A REST API consists of an assembly of interlinked resources. This set of resources is known as the REST API’s resource model.

# REST characteristics
Upon analysis, Fielding recognized that the Web’s scalability was governed by a set of key constraints. He and others set out to improve the Web’s implementation with a pragmatic approach: uniformly satisfy all of the constraints so that the Web could continue to expand.

The constraints, which Fielding grouped into six categories and collectively referred to as the Web’s architectural style, are:

##Stateless
Each request sent to the server must contain all the information about its status and is treated, independently of all other requests,and cannot take advantage of any stored context on the server.Session state is therefore kept entirely on the client.

This constraint induces the properties of:

* **Visibility** is improved because a monitoring system does not have to look beyond a single request datum in order to determine the full nature of the request.

* **Reliability** is improved because it eases the task of recovering from partial failures.

* **Scalability** is improved because not having to store state between requests, allows the server component to quickly free resources, and further simplifies implementation, because the server doesn't have to manage resource usage across requests.

## Uniform interface
The central feature that distinguishes the REST architectural style from other network-based styles is its emphasis on a uniform interface between components. By applying the software engineering principle of generality to the component interface, the overall system architecture is simplified and the visibility of interactions is improved. 

Implementations are decoupled from the services they provide, which encourages independent evolvability. The trade-off, though, is that a uniform interface degrades efficiency, since information is transferred in a standardized form rather than one which is specific to an application's needs. The REST interface is designed to be efficient for large-grain hypermedia data transfer, optimizing for the common case of the Web, but resulting in an interface that is not optimal for other forms of architectural interaction.

Web components interoperate consistently within the uniform interface’s four constraints, which Fielding identified as:
* Identification of resources
* Manipulation of resources through representations
* Self-descriptive messages
* Hypermedia as the engine of application state (HATEOAS)

The four interface constraints are explained in the following section (REST constraints).

##Client-server
The separation of concerns is the core theme of the Web’s client-server constraints. The Web is a client-server based system, in which clients and servers have distinct parts to play. They may be implemented and deployed independently, using any language or technology, so long as they conform to the Web’s uniform interface.

##Code on demand
The Web makes heavy use of code-on-demand, a constraint which enables web servers to temporarily transfer executable programs, such as scripts or plug-ins, to clients. Code-on-demand tends to establish a technology coupling between web servers and their clients, since the client must be able to understand and execute the code that it downloads on-demand from the server. For this reason, code-on-demand is the only constraint of the Web’s architectural style that is considered optional. Web browser-hosted technologies like Java applets, JavaScript, and Flash exemplify the code-on-demand constraint.

##Cache
Caching is one of web architecture’s most important constraints. The cache constraints instruct a web server to declare the cacheability of each response’s data. Caching response data can help to reduce client-perceived latency, increase the overall availability and reliability of an application, and control a web server’s load. In a word, caching reduces the overall cost of the Web.

A cache may exist anywhere along the network path between the client and server. They can be in an organization’s web server network, within specialized content delivery networks (CDNs), or inside a client itself.

#REST constraints
Roy Fielding documented REST based on the principles that emerged as the Web evolved (Fielding 2000). He noticed that Web servers, clients, and intermediaries shared some principles that gave them extensibility to work on the large-scale of the Internet. He identified four principles of REST (which he called constraints):
* Identification of resources.
* Manipulation of resources through representations.
* Self-descriptive messages.
* Hypermedia as the engine of application state (abbreviated HATEOAS).


##Identification of resources
Every designer of a Restful service must answer the question: What constitutes the resources of the system? Ideally, any concept within the system that has a representation should be exposed as a resource.

in REST resources are supposed to be accessed with self-descriptive messages (e.g. HTTP methods) that have well-defined semantics.

It is important to note that a resource is not a 'storage object' but is, instead, conceptual entity. Resources represent some identified item that can be accessed - nothing more. The identifier (URI) is passed from the client to the server where it is resolved into a resource that is returned from the server to the client. Just how the server uses the identifier to 'construct' the resource is of no real importance to the client.


##Manipulation of resources through representations
If resources support multiple representations, they can produce responses in different data formats. In HTTP, clients specify their preferred formats in Accept-* headers for content negotiation. By conforming to HTTP, RESTful Web services
can support multiple types of response (MIME) formats, just like the Web does, which makes it easy to comply with this principle. 

Many RESTful Web services support at least two response formats (typically XML and JSON).


##Self-descriptive messages
Each client request and server response is a message and REST-ful applications expect each message to the self-descriptive. That means each message contains all the information necessary to complete the task. Other ways to describe this type of message is "stateless" or "context-free." Each message passed between client and server can have a body (or 'entity body') and metadata.

RESTful applications also operate on the notion of a constrained set of message types that are fully understood by both client and server, which are the HTTP methods, four of them are widely used: GET, POST, PUT and DELETE.

##Hypermedia as the engine of application state (abbreviated HATEOAS)
Sharing representations by sending self-descriptive messages to identified resources changes the state of the application. For example, successfully POSTing a representation of a new "user record" to the server will change the state of the application by growing the list of users by one. Requesting a list of users (via GET) can return the new state of the application. Both POSTs and GETs are accomplished via hypermedia links.

In an HTML browser, GETs are accomplished by clicking on anchor tags that have an attribute ("href") which contains a resource URI. POSTs are handled by pressing the "Submit" button within a form tag that has a URI attribute ("action"). Note that the anchor and form elements were sent by the server to the client as part of the representation of the requested resource. In this way, a REST-ful application enables the server to inform the client of the possible ways to change the state of the application via hypermedia.

#REST web service Architecture
The building blocks of the Web are called resources. A resource is anything that can be named as a target of hypertext (e.g., a file, a script, a collection of resources). In response to a request for a resource, the client receives a
representation of that resource, which may have a different format than the resource owned by the server. Resources are manipulated via messages that have standard meanings; on the Web, these messages are the HTTP methods.


##Resources
* **Resources definition**
REST architecture treats every content as a resource. These resources can be text files, html pages, images, videos or dynamic business data. REST Server simply provides access to resources and REST client accesses and modifies the resources. 

Here each resource is identified by URIs/ global IDs. REST uses various representations to represent a resource where text, JSON, XML. XML and JSON are the most popular representations of resources.

A resource in REST is similar Object in Object Oriented Programming or similar to Entity in a Database. Once a resource is identified then its representation is to be decided using a standard format so that server can send the resource in above said format and client can understand the same format.

* **Good resources representation**
REST does not impose any restriction on the format of a resource representation. A client can ask for JSON representation where as another client may ask for XML representation of same resource to the server and so on. It is responsibility of the REST server to pass the client the resource in the format that client understands.

these points are important to be considered while designing a representation format of a resource in a RESTful web services:

**Understand-ability**: Both Server and Client should be able to understand and utilize the representation format of the resource.

**Completeness**: Format should be able to represent a resource completely. For example, a resource can contain another resource. Format should be able to represent simple as well as complex structures of resources.

**Linkablity**: A resource can have a linkage to another resource, a format should be able to handles such situations.

**URIs contains nouns not verbs**: these nouns are the resource's names.

However, at present most of the web services are representing resources using either XML or JSON format. There are plenty of libraries and tools available to understand, parse, and modfiy XML and JSON data.


##Methods
REST web services are services accessible via the network, so they are based on HTTP. In REST 
##Representation