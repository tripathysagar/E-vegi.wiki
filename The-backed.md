Welcome to the E-vegi wiki!
**Aim:** The given application should be allow both seller and the buyer should register and login themself. 

Basic functionality of the seller : 
- a seller should able to PUT the list of item he/she wanted to sell on the website. The data that needed to be sent by the seller are 
    1. name of the item to be sold, 
    2. its description, 
    3. a image for now we are acceepting the imagelink, 
    4. quantity Available to be sold
    5. min selling unit which 
    6. selling price per unit 
    7. location of the seller
- a seller should be able to see/GET its sold item list. It should contain each items details. #sold, #unsold, #balance, 


Basic functionality of the buyer:
- a buyer should be able GET all the item available.
- filter by location, item name and price
- user should be able to buy the item he/she wants to buy

---

## The Backend:

The section is devided in two section seller and buyer. The api end point in each section.

### Seller

1. #### signup using
    ```
    Request:
    POST /seller/signup
    headers: Content-Type: application/json
    body: 
        {
            "username": "abc@mail.com",
            "password": "password",
            "location": "madaskar"
        }

    response:   
    200 Ok
    {
        "message": "user created",
        "token": JWT TOKEN
    }
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | invalid email|400|Please enter valid username|
    | short password| 400|Please enter valid password|
    | username already exists| 409| username is already taken|

    Password should be encoded and saved in the db. Use crypto's `pbkdf2Sync`
2. #### signin using
    ```
    Request:
    POST /seller/signin
    headers: Content-Type: application/json
    body: 
        {
            "username": "abc@mail.com",
            "password": "password"
        }

    response:   
    200 Ok
    {
        "message": "signin sucessfull",
        "token": JWT TOKEN
    }
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | invalid email|400|Please enter valid input|
    | short password|400|Please enter valid input|
    | both or any field missing| 400| Please enter valid input|
    | valid email and invalid password| 401| Please check user username and password|
    | email that is not present | 401| Please register to login|
3. #### Add item to sell
    ```
    POST /seller/item
    headers: Content-Type: application/json
             Authorization: Bearer JWT code
    body:
    {
        "name": "mango",
        "description": "sweet mango",
        "imageLink" : "https://www.devgadmango.com/wp-content/uploads/2019/11/orignal-mango.png",
        "quantityAvailable":  "50kg",
        "minSellingUnit" : "500gm",
        "pricePerUnit": "500Rupee",
        "location": "Dadar"
    }
    Response: 
    201
    {
        "message" : "added item to be sold",
        "itemId": "192019019301923",
        "dateAdded" : Date the backend receives the request
    }
    ```
    Note: when saving data to the DB, server should be add another field known as "sellerId" which have to be fetched from the user data from the auth header.
4. #### sold History
    ```
    GET /seller/sold
    Authorization: Bearer JWT code
    Response:
    200-Ok
    {
        {
            "buyerId": 121323232,
            "itemId": 123456789,
            "name": "mango",
            "paymentSatus": "Done"/"Pending"/"Rejected",
            "unitBaught": "2kg",
            "price": 4000,
            "date": Date(when order placed),
            "buyerAdress": "Dum dum"
        }*  
    }
    ```
    Note: Fetch the data from the orderBook table where sellerId is same as the user logedin. And the order should done or not. The order need to be ordered wrt the date on which sold. Each oder need to send the data of each item so that it would be easier to render on the screen.
5. #### items that are left to be sold:
    ```
    GET /seller/item/unsold
    headers:
        Authorization: Bearer JWT code
    Response:
    200 OK
    {
        {
            return the status of each element whose QuantityAvailabe > 0
        }*
    }
    ```
6. #### seller/user
    Aim: Buyer view all the transaction/ order history

    ```
    Request:
    GET /seller/user
    headers: 
        Authorization: Bearer JWT code
    
    response:   
    200 Ok
    [
        {
            Each order done by the user along with it all its data
        }
    ]
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | with out Authorization|401|unauthorized access|
    | invalid auth code|401|unauthorized|








### Buyer:

1. #### signup using
    ```
    Request:
    POST /buyer/signup
    headers: 
        Content-Type: application/json
    body: 
        {
            "username": "abc@mail.com",
            "password": "password",
            "address":  "Address of the user",
            "firstName": "dom",
            "lastName": "torreto"
        }

    response:   
    200 Ok
    {
        "message": "user created",
        "token": JWT TOKEN
    }
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | invalid email|400|Please enter valid username|
    | short password| 400|Please enter valid password|
    | username already exists| 409| username is already taken|

    Note: Password should be encoded and saved in the db. Use crypto's `pbkdf2Sync`. The bag object which is a list of objects containing `itemId` and `quantity` of each item. The bag need to be initialize to empty. The user need to send address during account creation. The UI need to handle landmark, PIN, PO, state.
2. #### signin using
    ```
    Request:
    POST /buyer/signin
    headers: 
        Content-Type: application/json
    body: 
        {
            "username": "abc@mail.com",
            "password": "password"
        }

    response:   
    200 Ok
    {
        "message": "user signin",
        "token": JWT TOKEN
    }
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | invalid email|401|Invalid data|
    | short password|401|Invalid data|
    | both or any field missing| 400| missing mandetory data|
3. #### get the unsold items:
    ```
    Request:
    POST /buyer/items
    headers: 
        Authorization: Bearer JWT code
    
    response:   
    200 Ok
    [
        {
            object of unsold items.
        }
    ]
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | with out Authorization|401|unauthorized access|
    | invaild auth code|401|unauthorized|
4. #### get user
    Aim: to get the current user's first name and cardinality of set of items in  the bag.
    ```
    Request:
    POST /buyer/user
    headers: 
        Authorization: Bearer JWT code
    
    response:   
    200 Ok
    [
        {
            "firstName": "dom",
            "bag": 4{the no of items are in the bags 0 if the bag is empty}
        }
    ]
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | with out Authorization|401|unauthorized access|
    | invaild auth code|401|unauthorized|
5. #### checkout
    Aim: after buyer trying to proceed the payment of the items. For now it will be a mock operation. Have a mock placeholder to reject a transaction.

    ```
    Request:
    POST /buyer/user
    headers: 
        Authorization: Bearer JWT code
    
    response:   
    200 Ok
    [
        {
            "firstName": "dom",
            "bag": 4{the no of items are in the bags 0 if the bag is empty}
        }
    ]
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | with out Authorization|401|unauthorized access|
    | invalid auth code|401|unauthorized|
6. #### buyer/user
    Aim: Buyer view all the transaction/ order history

    ```
    Request:
    GET /buyer/user
    headers: 
        Authorization: Bearer JWT code
    
    response:   
    200 Ok
    [
        {
            Each order done by the user along with it all its data
        }
    ]
    ```
    |Scenario|Code|message|
    |:--------|:----|:-------|
    | with out Authorization|401|unauthorized access|
    | invalid auth code|401|unauthorized|




