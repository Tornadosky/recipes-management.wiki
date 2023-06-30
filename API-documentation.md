## Introduction:
This API allows users to create, read, update, and delete recipes. 

Recipes are represented by the Recipe model, which includes name, image URL, ingredients, categories, types, and preparation time. 

Users are represented by the User model, which includes username, email, password, and roles.

## API Endpoints:

### Recipes

<br/>

```GET /api/recipes```

<details>
<summary>Get with filter or without</summary>
<br/>

- Description: This endpoint returns a list of recipes filtered by optional query parameters.

- Query Parameters:

  - types: a list of recipe types to filter by (optional)

  - categories: a list of recipe categories to filter by (optional)

  - preparationTime: the maximum preparation time in minutes to filter by (optional)

- Response:

  - Status Code: 200 OK

  - Body: a JSON array of Recipe objects
</details>

```GET /api/recipes/search```

<details>
<summary>Get with search phrase</summary>
<br/>

- Description: This endpoint returns a list of recipes that match a search phrase (only the "name" field).

- Query Parameters:

  - searchPhrase: the search phrase to match recipes against

- Response:

  - Status Code: 200 OK

  - Body: a JSON array of Recipe objects
</details>

```GET /api/recipes/{id}```

<details>
<summary>Get by ID</summary>
<br/>

- Description: This endpoint returns a single recipe by its ID.

- Path Parameters:

  - id: the ID of the recipe to retrieve

- Response:

  - Status Code: 200 OK

  - Body: a JSON object representing the Recipe
</details>

```GET /api/recipes/{id}/pdf```

<details>
<summary>Get PDF by ID</summary>
<br/>

- Description: This endpoint generates a PDF of a single recipe by its ID.
- Path Parameters:
  - id: the ID of the recipe to generate a PDF for
- Response:
  - Status Code: 200 OK
  - Body: a PDF file
</details>

```POST /api/recipes```

<details>
<summary>Create recipe</summary>
<br/>

- Description: This endpoint creates a new recipe.
- Authentication: The request should include the JWT token in the cookie header.
- Request Body: a JSON object representing the Recipe
- Response 1:
  - Status Code: 201 Created
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```PUT /api/recipes/{id}```

<details>
<summary>Update recipe</summary>
<br/>

- Description: This endpoint updates an existing recipe by its ID.
- Authentication: The request should include the JWT token in the cookie header.
- Path Parameters:
  - id: the ID of the recipe to update
- Request Body: a JSON object representing the updated Recipe
- Response 1:
  - Status Code: 204 No Content
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```DELETE /api/recipes/{id}```

<details>
<summary>Delete recipe</summary>
<br/>

- Description: This endpoint deletes an existing recipe by its ID.
- Authentication: The request should include the JWT token in the cookie header.
- Path Parameters:
  - id: the ID of the recipe to delete
- Response 1:
  - Status Code: 204 No Content
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

### Categories and Types

<br/>

```GET /api/categories```

<details>
<summary>Get all categories</summary>
<br/>

- Description: This endpoint prints all categories.
- Response:
  - Status Code: 200 OK
  - Body: Array with JSON objects
</details>

```GET /api/categories/{name}```

<details>
<summary>Get category by name</summary>
<br/>

- Description: This endpoint gets the category by name.
- Response:
  - Status Code: 200 OK
  - Body: JSON object
</details>

```POST /api/types```

<details>
<summary>Create new type</summary>
<br/>

- Description: This endpoint creates a new type.
- Authentication: The request should include the JWT token (role "Admin") in the cookie header.
- Request Body: a JSON object representing the Type (only "name")
- Response 1:
  - Status Code: 200 OK
- Response 2:
  - Status Code: 400 Bad Request
  - Error message: "Type with such name already exists"
</details>

```DELETE /api/types/{id}```

<details>
<summary>Delete type by ID</summary>
<br/>

- Description: This endpoint deletes a type.
- Authentication: The request should include the JWT token (role "Admin") in the cookie header.
- Request Parameter: id as ObjectId String
- Response:
  - Status Code: 204 No Content
</details>

### Images

<br/>

```GET /api/images/{id}```

<details>
<summary>Get image by ID</summary>
<br/>

- Description: Get the image by ID.
- Response:
  - Status Code: 200 OK
  - Body: JSON object representing ImageData (ID, name, type, data(base64))
</details>

```GET /api/images?name=```

<details>
<summary>Get image by name</summary>
<br/>

- Description: Get the image by name.
- Request Parameters: name - full name of an image
- Response:
  - Status Code: 200 OK
  - Body: Image itself as bytes
</details>

```POST /api/images```

<details>
<summary>Add image</summary>
<br/>

- Description: Add image
- Request Parameters: 
  - image: the image itself 
- Response:
  - Status Code: 200 OK
  - Body: ImageData as JSON
</details>

### Users

<br/>

```POST /api/auth/register```

<details>
<summary>Register user</summary>
<br/>

- Description: This endpoint registers a new User.
- Request Body: a JSON object representing the User
- Response 1:
  - Status Code: 200 OK
  - Body: JSON with message
- Response 2:
  - Status Code: 400 Bad Request
  - Body: JSON with an error message (username/email)
</details>

```POST /api/auth/login```

<details>
<summary>Log in as user</summary>
<br/>

- Description: This endpoint allows a User to log in.
- Request Body: a JSON object with username and password
- Response 1:
  - Status Code: 200 OK
  - Body: JSON with userId, username, email, and roles
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON with an error message ("Bad credentials")
</details>

### User-Recipe information

<br/>

```GET /api/user/me```

<details>
<summary>Get User Profile</summary>
<br/>

- Description: This endpoint allows you to retrieve the user information for the currently authenticated user.
- Authentication: The request should include the JWT token in the cookie header.
- Response 1:
  - Status Code: 200 OK
  - Body: JSON object containing user information, including userId, username, email, and password.
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```GET /api/user/me/recipes```

<details>
<summary>Get User Recipes</summary>
<br/>

- Description: This endpoint allows you to retrieve created recipes associated with the currently authenticated user.
- Authentication: The request should include the JWT token in the cookie header.
- Response 1:
  - Status Code: 200 OK
  - Body: JSON array containing a list of recipes associated with the authenticated user.
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```GET /api/user/me/favourites```

<details>
<summary>Get User's Favorite Recipes</summary>
<br/>

- Description:This endpoint allows you to retrieve the favorite recipes of the currently authenticated user.
- Authentication: The request should include the JWT token in the cookie header.
- Response 1:
  - Status Code: 200 OK
  - Body: JSON array containing a list of favorite recipes associated with the authenticated user.
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```PUT /api/user/like/{recipeID}```

<details>
<summary>Like Recipe</summary>
<br/>

- Description:This endpoint allows the currently authenticated user to like a recipe by its ID.
- Authentication: The request should include the JWT token in the cookie header.
- Path Parameters:
  - recipeId (ObjectId): The ID of the recipe to be liked.
- Response 1:
  - Status Code: 200 OK
  - Body: Empty response body.
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

```DElETE /api/user/unlike/{recipeID}```

<details>
<summary>Unlike Recipe</summary>
<br/>

- Description:This endpoint allows the currently authenticated user to unlike a recipe by its ID.
- Authentication: The request should include the JWT token in the cookie header.
- Path Parameters:
  - recipeId (ObjectId): The ID of the recipe to be liked.
- Response 1:
  - Status Code: 200 OK
  - Body: Empty response body.
- Response 2:
  - Status Code: 401 Unauthorized
  - Body: JSON object with an error message ("Full authentication is required to access this resource.")
</details>

#### Possible Responses:

- 200 OK: The request was successful, and the response body contains the requested data.

- 201 Created: The request was successful, and a new resource has been created.

- 204 No Content: The request was successful, and there is no response body.

- 400 Bad Request: The request is invalid or malformed.

- 401 Unauthorized: The request is applied because it lacks valid authentication credentials for the target resource.
 
- 403 Forbidden: The server understood the request, but the client does not have the necessary permissions to access the requested resource.

- 404 Not Found: The requested resource does not exist.

- 500 Internal Server Error: An error occurred on the server.
