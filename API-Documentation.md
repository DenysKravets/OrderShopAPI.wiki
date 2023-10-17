**Add product**
----
  This methods allows administrator / manager to add products to application using authentication key,
  for testing purpuses this key can be used "LNEV8aJib8JtQGwLWiYr7WiplBnweuF2"

* **URL**

  /api/addProduct

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `auth_key=[string]`

* **Data Params**

  **Structure:** `{
				"name": string,
				"quantity": integer,
				"price": float
			}` <br />
  **Example:** `{
				"name": "keyboard",
				"quantity": 10,
				"price": 1.4
			}`

* **Success Response:**

  * **Code:** 200 <br />
    **Structure:** `{
				"name": string,
				"quantity": integer,
				"price": float
			}` <br />
    **Example:** `{
				"name": "keyboard",
				"quantity": 10,
				"price": 1.4
			}`
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST <br />
    **Structure:** `{
					"timestamp": string format("yyyy-MM-dd hh:mm:ss.SSS"),
					"code": integer,
					"status": string,
					"message": string
				}` <br />
    **Example:** `{
					"timestamp": "2023-10-17 02:10:16.364",
					"code": 400,
					"status": "BAD_REQUEST",
					"message": "Incorrect authentication key."
				}`

**Get All Products**
----
  This methods allows manager / user to retrieve product information and make their order based on this information.

* **URL**

  /api/allProducts

* **Method:**

  `GET`
  
*  **URL Params**
  
  None

* **Data Params**

  None

* **Success Response:**
  
  

  * **Code:** 200 <br />
    **Structure:** `[
				{
					"id": string,
					"name": string,
					"quantity": integer,
					"price": float
				}
			]` <br />
    **Example:** `[
				{
					"id": "ff685ec1-2ba8-4702-b766-4ffeed53e66d",
					"name": "keyboard",
					"quantity": 10,
					"price": 29.99
				},
				{
					"id": "4765ee1b-7456-4704-b666-cfe8985877e0",
					"name": "house_lamp",
					"quantity": 23,
					"price": 49.99
				}
			]`
 
* **Error Response:**

  None

**Place Order**
---
This method allows user to place and order for a quantity of products based on id aquired from allProducts method.
It returns payment information that has to be paid using doPayment method, if not payed in 10 minutes order expires.

* **URL**

  /api/placeOrder

* **Method:**
  
  <_The request type_>

  `POST`
  
*  **URL Params**

  None

* **Data Params**

  **Structure:** `{
			"productId": string,
			"quantity": integer
		}` <br />
  **Example:** `{
			"productId": "ff685ec1-2ba8-4702-b766-4ffeed53e66d",
			"quantity": 1
		}`

* **Success Response:**

  * **Code:** 200 <br />
    **Structure:** `{
				"paymentId": string
			}` <br />
    **Example:** `{
				"paymentId": "b1f4ef0b-48fe-47f8-ac71-caf0f5a04b6e"
			}`
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST <br />
    **Structure:** `{
					"timestamp": string format("yyyy-MM-dd hh:mm:ss.SSS"),
					"code": int,
					"status": string,
					"message": string
				}` <br />
    **Example:** `{
					"timestamp": "2023-10-17 08:51:37.558",
					"code": 400,
					"status": "BAD_REQUEST",
					"message": "Not enough product quantity."
				}`

  OR

  * **Code:** 400 BAD_REQUEST <br />
    **Structure:** `{
					"timestamp": string format("yyyy-MM-dd hh:mm:ss.SSS"),
					"code": int,
					"status": string,
					"message": string
				}` <br />
    **Example:** `{
					"timestamp": "2023-10-17 08:51:37.558",
					"code": 400,
					"status": "BAD_REQUEST",
					"message": "Specified product doesn't exist."
				}`


**Do Payment**
----
  This method allows user to pay for order, thus placing it into order queue.

* **URL**

  /api/doPayment

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Structure:** `{
			"paymentId": string,
			"paymentInfo": string
		}` <br />
  **Example:** `{
			"paymentId": "4765ee1b-7456-4704-b666-cfe8985877e0",
			"paymentInfo": "217671136712367"
		}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** Empty
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST <br />
    **Structure:** `{
				"timestamp": string format("yyyy-MM-dd hh:mm:ss.SSS"),
				"code": integer,
				"status": string,
				"message": string
			}` <br />
    **Example:** `example
			{
				"timestamp": "2023-10-17 08:57:43.073",
				"code": 400,
				"status": "BAD_REQUEST",
				"message": "Payment credentials incorrect or expired."
			}` <br />



