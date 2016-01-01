## web services definition
According to the W3C definition (World Wide Web Consortium), a web service is a callable application via Internet ,by another application of another website, allowing the exchange of data so the calling application can integrate the results of the exchange to its own analysis.

so, they are services that are exposed to the internet for a programmatic access; they are online APIs that are callable through the network.

## web services types
there are two types of web services: SOAP web services and REST web services
### SOAP web services
SOAP is the acronym for Simple Object Access Protocol.It is a messaging protocol that allows programs that run on disparate operating systems (such as Windows and Linux) to communicate, using Hypertext Transfer Protocol (HTTP) and its Extensible Markup Language (XML).

It specifies exactly how to encode an HTTP header and an XML file, so that a program in one computer can call a program in another computer and pass along information. It also specifies how the called program can return a response. 
Despite its frequent pairing with HTTP, SOAP supports other transport protocols as well.

it is a standard for encoding messages in XML that invoke functions in other applications.SOAP is analogous to Remote Procedure Calls (RPC), used in many technologies such as DCOM and CORBA, but eliminates some of the complexities of using these interfaces. 

It enables applications to call functions from other applications, running on any hardware platform, regardless of different operating systems or programming languages.

##REST web services
REST is the acronym for REpresentational State Transfer. It is not a protocol or format, unlike SOAP, HTTP, or CPR, but it is an architectural style, and an approach to communications that is often used in the development of Web services.

REST is inspired by the strong web architecture based on HTTP, but it is not only dependent on the web and can use protocols other than HTTP.

## REST utilization
REST is used in the development of the applications that are:
* **Resource Oriented Architecture (ROA)**
this is a style of software architecture and programming paradigm, for designing and developing software in the form of resources. These resources are software components: discrete pieces of code or data structures.


* **Data Oriented Architecture (DOA)**
they are software solutions for information and data management. The two primary functions of these systems are acquisition and presentation of information.
Information acquisition is typically performed using data entry forms or via interfacing with external data sources.

##REST characteristics
###Stateless
Each request sent to the server must contain all the information about its status and is treated, independently of all other requests,and cannot take advantage of any stored context on the server.Session state is therefore kept entirely on the client.

This constraint induces the properties of:

* **Visibility** is improved because a monitoring system does not have to look beyond a single request datum in order to determine the full nature of the request.

* **Reliability** is improved because it eases the task of recovering from partial failures.

* **Scalability** is improved because not having to store state between requests, allows the server component to quickly free resources, and further simplifies implementation, because the server doesn't have to manage resource usage across requests.

###Uniform interface
The central feature that distinguishes the REST architectural style from other network-based styles is its emphasis on a uniform interface between components. By applying the software engineering principle of generality to the component interface, the overall system architecture is simplified and the visibility of interactions is improved. 

Implementations are decoupled from the services they provide, which encourages independent evolvability. The trade-off, though, is that a uniform interface degrades efficiency, since information is transferred in a standardized form rather than one which is specific to an application's needs. The REST interface is designed to be efficient for large-grain hypermedia data transfer, optimizing for the common case of the Web, but resulting in an interface that is not optimal for other forms of architectural interaction.

###Resource identification through URI
 A RESTful web service exposes a set of resources that identify the targets of the interaction with its clients. Resources are identified by URIs, which provide a global addressing space for resource and service discovery

##REST web service elements
###Resources

###Methods
###Representation