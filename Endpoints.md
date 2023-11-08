Endpoints Plant

GETAllPlants 

Description: Retrieve a list of all available plants in the flower shop.

http://localhost:8080/api/v1/plants/getAllPlants



    [{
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
Description: Retrieve details of a specific plant by its ID.

http://localhost:8080/api/v1/plants/getPlantById/3b5ed38b-8aa1-4bf7-972d-91cd320d85a4

`{

    "id": "3b5ed38b-8aa1-4bf7-972d-91cd320d85a4",
    "plantName": "rose",
    "plantColor": "red",
    "plantOrigin": "Holland"
}`

***

DELETE deletePlantById

Description: Delete a plant by its ID.

http://localhost:8080/api/v1/plants/deletePlantById/6fd9b62d-144a-48b9-beb7-8a027829816c


   {

        "id": "1111",
        "plantName": "rose",
        "plantColor": "red-yellow",
        "plantOrigin": "Cuba"
    }

***

POST createPlant 
Description: Create a new plant.
http://localhost:8080/api/v1/plants/createPlant
body -raw-JSON - Send



{       "id": "1111",
        "plantName": "rose",
        "plantColor": "red-yellow",
        "plantOrigin": "Cuba"
    }



PUT updatePlant/id

http://localhost:8090/api/v1/plants/updatePlant/5555
Description: Update the details of a specific plant.

 {

        "id": "46e26454-6be2-4769-8e01-ada659af2666",
        "plantName": "rose",
        "plantColor": "red",
        "plantOrigin": "Holland"
    },
    {
        "id": "da0538cd-660a-4a4f-89d6-a14be416bbc1",
        "plantName": "lily",
        "plantColor": "rose",
        "plantOrigin": "Holland"
    },
    {
        "id": "d0745d48-7a44-46f6-ab5c-f07c9f01b845",
        "plantName": "iris",
        "plantColor": "violet",
        "plantOrigin": "Holland"
    },
    {
        "id": "5f4d3e73-d54d-4811-a49d-c29edb246c67",
        "plantName": "sunflower",
        "plantColor": "yellow",
        "plantOrigin": "Holland"
    },
    {
        "id": "cacae4a6-13ee-4066-8060-4c467a82f8a6",
        "plantName": "rose",
        "plantColor": "white",
        "plantOrigin": "Holland"
    },
    {
        "id": "bcce6598-f545-4152-bdec-273394aa2776",
        "plantName": "violet",
        "plantColor": "violet",
        "plantOrigin": "Germany"
    },
    {
        "id": "9cc8baee-6276-4a6a-a122-e76494b761ca",
        "plantName": "jasmine",
        "plantColor": "white",
        "plantOrigin": "Holland"
    },
    {
        "id": "21580d4e-ad2e-41ef-baad-9de7eb32c9af",
        "plantName": "lotus",
        "plantColor": "rose",
        "plantOrigin": "Holland"
    },
    {
        "id": "ed4b90dc-103d-41cb-9bca-b6d8526f415e",
        "plantName": "tulip",
        "plantColor": "black",
        "plantOrigin": "Germany"
    },
    {
        "id": "363f66a6-83bd-4daa-8c36-7e2ecc4448a6",
        "plantName": "tulip",
        "plantColor": "red",
        "plantOrigin": "Holland"
    },
    {
        "id": "1111",
        "plantName": "rose",         //**new Plant created**
        "plantColor": "red",
        "plantOrigin": "Holland"
    },
    { 
        "id": "1111",                  //**Plant updated**
        "plantName": "rose",
        "plantColor": "**red-yellow**",
        "plantOrigin": "**Cuba**"
    }
]



