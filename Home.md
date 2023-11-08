Welcome to the MyFlowerShopProject wiki!

### Project Summary

The Flower Shop REST API is a web service built using Java Spring Boot, designed to manage information about plants and bouquets for a flower shop. This API allows clients to perform various operations, such as retrieving details about plants, creating bouquets, and more. It follows RESTful principles, making it easy to integrate into various applications. This API can be extended to include additional features, such as order management, customer accounts, and more, to create a comprehensive flower shop solution.

***
### UML of Project [MyFlowerShop UML](https://www.mermaidchart.com/app/projects/3d6d9caa-829d-408d-a615-07ad7570f5bf/diagrams/7ce221dc-d729-4535-bf8e-c321180a362f/version/v0.1/edit)

***
### Domains

Model

Controller

RestController

Repository

Service

Utilities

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

3. https://github.com/savasto/MyFlowerShopProject/tree/master/demo3 - Version 2.0 Only Class Plant with H2 and CRUD, PUT to check

***
[Endpoints Plants](https://github.com/savasto/MyFlowerShopProject/wiki/Endpoints)

[Endpoint ActivityLogs](https://github.com/savasto/MyFlowerShopProject/wiki/Endpoints-activity-logs)


***
### Tools and Libraries

Java Spring Boot: The backend framework for building the API.

RESTful principles: Follows best practices for designing a RESTful API.

JSON: Data is exchanged in JSON format.

Data Base: H2.
