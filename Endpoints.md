Endpoints

[GETAllPlants](http://localhost:8080/api/v1/plants/getAllPlants)


http://localhost:8080/api/v1/plants/getAllPlants
[

    {
        "id": "6b1da367-2e3c-4164-92d0-738e30b35b92",
        "plantName": "rose",
        "plantColor": "red",
        "plantOrigin": "Holland"
    },
    {
        "id": "c82a4f47-47c1-4bba-8c2e-394e938461a1",
        "plantName": "lily",
        "plantColor": "rose",
        "plantOrigin": "Holland"
    },
    {
        "id": "50405914-a882-439f-8b06-16312587ac5a",
        "plantName": "iris",
        "plantColor": "violet",
        "plantOrigin": "Holland"
    },
    {
        "id": "31d3e3d1-34b4-44f2-83a1-26bdee0e2f8b",
        "plantName": "sunflower",
        "plantColor": "yellow",
        "plantOrigin": "Holland"
    },
    {
        "id": "83ad1054-a916-4678-878d-e3ca06e60242",
        "plantName": "rose",
        "plantColor": "white",
        "plantOrigin": "Holland"
    },
    {
        "id": "2c43a967-4e2f-4977-bdf7-128ddd0c5701",
        "plantName": "violet",
        "plantColor": "violet",
        "plantOrigin": "Germany"
    },
    {
        "id": "3c5063e9-09a6-4846-bdc1-41676cc3628b",
        "plantName": "jasmine",
        "plantColor": "white",
        "plantOrigin": "Holland"
    },
    {
        "id": "ff635aa5-18f3-457d-aa81-23c0dd4c3518",
        "plantName": "lotus",
        "plantColor": "rose",
        "plantOrigin": "Holland"
    },
    {
        "id": "69b6f33c-8ab3-4e2a-b328-dd5a1ee37d69",
        "plantName": "tulip",
        "plantColor": "black",
        "plantOrigin": "Germany"
    },
    {
        "id": "9fc6cd72-bf65-41c8-9f2b-44bff22fb457",
        "plantName": "tulip",
        "plantColor": "red",
        "plantOrigin": "Holland"
    }
]
***
GET getPlantById

http://localhost:8080/api/v1/plants/getPlantById/3b5ed38b-8aa1-4bf7-972d-91cd320d85a4

`{

    "id": "3b5ed38b-8aa1-4bf7-972d-91cd320d85a4",
    "plantName": "rose",
    "plantColor": "red",
    "plantOrigin": "Holland"
}`

***

DELETE deletePlantById

http://localhost:8080/api/v1/plants/deletePlantById/6fd9b62d-144a-48b9-beb7-8a027829816c

{

    "id": "6fd9b62d-144a-48b9-beb7-8a027829816c",
    "plantName": "rose",
    "plantColor": "red",
    "plantOrigin": "Holland"
}

