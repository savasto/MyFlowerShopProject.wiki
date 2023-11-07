Welcome to the MyFlowerShopProject wiki!

Introduction
***
Project Summary

UML of Project [MyFlowerShop UML](https://www.mermaidchart.com/app/projects/3d6d9caa-829d-408d-a615-07ad7570f5bf/diagrams/7ce221dc-d729-4535-bf8e-c321180a362f/version/v0.1/edit)

***
**Domains**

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
Iterations

1. https://github.com/savasto/MyFlowerShopProject/tree/master/demo  - Version 0.2 of MyFlowerShop activity logs corrected

2. https://github.com/savasto/MyFlowerShopProject/tree/master/demo2 - Version 1.0 Plant Service with ArrayList, PlantRestController with CRUD

3. https://github.com/savasto/MyFlowerShopProject/tree/master/demo3 - Version 2.0 Only Class Plant with H2 and CRUD, PUT to check

***
Endpoints
(https://elements.getpostman.com/redirect?entityId=19939144-9469f6fe-60f5-4339-84af-e506bce7ba2d&entityType=collection)
***
Tools and Libraries
