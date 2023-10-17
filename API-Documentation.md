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

  Null

* **Success Response:**

  * **Code:** 200 <br />
    **Structure** `{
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

  Null

