
## Create these 10 issue titles and bodies

### 1. Create a product in the catalog
**As a** catalog manager  
**I need** to create a product in the catalog  
**So that** new products can be offered to customers  

### 2. Retrieve a product from the catalog
**As a** customer  
**I need** to retrieve a product from the catalog  
**So that** I can view its details  

### 3. Update a product in the catalog
**As a** catalog manager  
**I need** to update a product in the catalog  
**So that** product information stays accurate  

### 4. Delete a product from the catalog
**As a** catalog manager  
**I need** to delete a product from the catalog  
**So that** discontinued products are removed  

### 5. Like a product in the catalog
**As a** customer  
**I need** to like a product in the catalog  
**So that** I can show preference for products I enjoy  

### 6. Dislike a product in the catalog
**As a** customer  
**I need** to dislike a product in the catalog  
**So that** I can indicate products I do not prefer  

### 7. List all products in the catalog
**As a** shopper  
**I need** to list all products in the catalog  
**So that** I can browse the available items  

### 8. Query a subset of products in the catalog
**As a** shopper  
**I need** to query a subset of products in the catalog  
**So that** I can find products matching specific criteria  

### 9. Host the catalog in the cloud
**As a** operations engineer  
**I need** the catalog to be hosted in the cloud  
**So that** it is available and scalable  

### 10. Automate deployment of new changes to the cloud
**As a** DevOps engineer  
**I need** deployment of new changes to the cloud to be automated  
**So that** releases are faster and less error-prone  

## Add these acceptance criteria to the top 5 stories

### Story 1 — Create product
```gherkin
Given valid product information
When a new product is submitted to the catalog
Then the product should be created and stored in the catalog

Given a product exists in the catalog
When the product is requested by its identifier
Then the product details should be returned

Given a product exists in the catalog
When updated product information is submitted
Then the existing product should be updated in the catalog

Given a product exists in the catalog
When a delete request is submitted for that product
Then the product should be removed from the catalog

Given a product exists in the catalog
When a customer likes the product
Then the product's like count should increase by one
