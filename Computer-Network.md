This page mainly focuses on common interview topics and questions related to network. But it will be organized in a top-down approach as in some textbooks.

此篇主要围绕常见的面试类计网问题（八股文）展开，但依然沿用部分课本中自顶向下的方式组织内容（即从整体架构到应用层直至物理层的方式）。

## Menu
>[Network Architecture(OSI)/Layers](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#network-architectureosilayers)

>[TCP](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#tcp)
* [TCP Handshakes]()
* [TCP Flow Control/流量控制]()
* [TCP Congestion Control/拥塞控制]()
* [TCP vs. UDP]()

>[HTTP&HTTPS](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#httphttps)
* [HTTP Cache](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http-cache)
* [HTTP Cookies](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http-cookies)
* [HTTP Messages](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http-messages)
* [HTTP Sessions](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http-sessions)
* [HTTP Headers](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http-headers)
* [HTTP & REST](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http--rest)
* [HTTP & CRUD](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#http--crud)
* []()

>[DNS](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#dns)

>[ARP](https://github.com/Leoni71/ComputerScienceWiki/wiki/Computer-Network#arp)

## Network Architecture(OSI)/Layers

## TCP

## HTTP&HTTPS
### HTTP Cache

### HTTP Cookies

### HTTP Messages

### HTTP Sessions

### HTTP Headers

### HTTP & REST
REST, Representational State Transfer, in this style, the implementation of the client and the server are done independently without each knowing about the other. This means that the code on the client/server side can be changed at any time without affecting the other side. 

REST-compliant systems, often called RESTful systems. It is said that RESTful systems are stateless. In the Client-Server architecture, stateless means the server does not need to know anything about what state the client is in and vice versa. HTTP fits well with the REST style: the client and the server communicate through sending "messages" to one another. Statelessness of REST means the server and the client must understand any message received, without seeing previous messages.

To be clear, **REST is the way HTTP should be used.** Today we only use a tiny bit of the HTTP protocol's methods – namely `GET` and `POST`. The REST way to do it is to use all of the protocol's methods. For example, REST dictates the usage of `DELETE` to erase a document (be it a file, state, etc.) behind a URI, whereas, with HTTP, you would misuse a `GET` or `POST` query like `...product/?delete_id=22`.
### HTTP & CRUD
CRUD refers to the four basic operations of storage management(direct manipulation of the contents of storage locations by users): _create, read, update,_ and _delete._ CRUD operations are **idempotent**, meaning that multiple applications of the same operation have the same effect on a storage as a single application.

Data can be put in a location of a storage. The fundamental feature of a storage location is that it has a readable and updatable content (state). These _read_ and _update_ operations are the two basic operations on a storage and are known as the _load–update pair_ (LUP).

Before a storage location can be read or updated, it needs to be available. A storage location can be made either available or unavailable for usage. These _create_ and _delete_ operations are the two other basic operations on a storage.

Almost all internet consumer-related software uses CRUD; you use it every time you ask an application to take your new data or modify the existing one.

The basic HTTP verbs corresponding to CRUD operations are:
* **GET** -- retrieve a specific resource (by id) or a collection of resources
* **POST** -- create a new resource
* **PUT** -- update a specific resource (by id)
* **DELETE** -- remove a specific resource by id

## DNS

## ARP
