Welcome to the MyFlowerShopProject wiki!

### Project Summary

The Flower Shop REST API is a web service built using Java Spring Boot, designed to manage information about plants and bouquets for a flower shop. This API allows clients to perform various operations, such as retrieving details about plants, creating bouquets, and more. It follows RESTful principles, making it easy to integrate into various applications. This API can be extended to include additional features, such as order management, customer accounts, and more, to create a comprehensive flower shop solution.

https://violetamataro.wixsite.com/violetamataro

***
### UML of Project [MyFlowerShop UML](https://www.mermaidchart.com/app/projects/3d6d9caa-829d-408d-a615-07ad7570f5bf/diagrams/7ce221dc-d729-4535-bf8e-c321180a362f/version/v0.1/edit)

***
 ### Domains 
Domains define the structure and attributes of data, serving as a blueprint for the actual data objects stored in database. 

**Model** represent the core data objects or concepts in API. In this Flower Shop API, the "Plant" and "Bouquet" considered domains.

**Controller** A controller is responsible for handling incoming HTTP requests, routing them to the appropriate processing logic, and returning an HTTP response. It acts as an intermediary between the client and the application's core functionality. Controller provides a clear separation of concerns by managing the request-handling process. Controller also help maintain the API's structure and routing.

**RestController** is a specialized type of controller in Spring Boot designed specifically for RESTful APIs. It combines the @Controller and @ResponseBody annotations, making it convenient for returning data directly in JSON or XML format, often used for RESTful endpoints. RestControllers simplify the process of developing RESTful APIs by allowing to return data as JSON or XML.

**Repository** A repository is responsible for data access and persistence. It interacts with the database, whether relational or NoSQL, to perform CRUD (Create, Read, Update, Delete) operations on domain objects. Repositories abstract the database access layer, making it easier to work with data and reducing the complexity of database interactions.

**Service** contain the business logic of an application. They encapsulate operations that manipulate domain objects, perform complex operations, and coordinate interactions between multiple repositories. Services promote the separation of concerns by centralizing the application's business logic, making it easier to maintain and test.

**Utilities** , also known as helper classes or utility classes, provide common functionalities that can be reused throughout the API. They contain methods that perform tasks like data validation, date formatting, or other generic tasks.

***
Model
**Plant**
`

    private String id;

    private String plantName;

    private String plantColor;

    private String plantOrigin;
`
***
The "Activity Logs" feature in the REST API is a valuable component that helps in monitoring and tracking incoming requests and their associated headers. By logging activity, you can gain insights into how the API is being used, diagnose issues, and improve the overall performance and security of your service.

**ActivityLog**

`  private String id;

   private String ip;

   private String operationMethod;

   private String operation;

   private String user;

   private Timestamp time; 

   private String status;

   private String endpoint;

   private String domain;

   private String restMethod;

   private String version;`


***
### Iterations

1. https://github.com/savasto/MyFlowerShopProject/tree/master/demo  - Version 0.2 of MyFlowerShop activity logs corrected

2. https://github.com/savasto/MyFlowerShopProject/tree/master/demo2 - Version 1.0 Plant Service with ArrayList, PlantRestController with CRUD

3. https://github.com/savasto/MyFlowerShopProject/tree/master/demo3 - Version 2.0 Only Class Plant with H2 and CRUD

***
[Endpoints Plants](https://github.com/savasto/MyFlowerShopProject/wiki/Endpoints)

[Endpoint ActivityLogs](https://github.com/savasto/MyFlowerShopProject/wiki/Endpoints-activity-logs)


***
### Tools and Libraries

Java Spring Boot: The backend framework for building the API.

RESTful principles: Follows best practices for designing a RESTful API.

JSON: Data is exchanged in JSON format.

Data Base: H2.
