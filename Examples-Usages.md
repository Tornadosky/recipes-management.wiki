<details>
<summary>Get recipes with or without filter</summary>
<br/>

```GET /api/recipes```

- Retrieve all recipes with no filters:

  - Request: *GET /api/recipes*

  - Response: 200 OK, [Recipe1, Recipe2, Recipe3, ...]

- Retrieve all recipes with types filter:

  - Request: *GET /api/recipes?types=vegetarian,vegan*

  - Response: 200 OK, [VegetarianAndVeganRecipe1, VegetarianAndVeganRecipe2, ...]

- Retrieve all recipes with categories filter:

  - Request: *GET /api/recipes?categories=desserts,appetizers*

  - Response: 200 OK, [DessertAndAppetizerRecipe1, DessertAndAppetizerRecipe2, ...]

- Retrieve all recipes with preparation time filter (finds <= preparationTime):

  - Request: *GET /api/recipes?preparationTime=20*

  - Response: 200 OK, [Recipe1, Recipe3, ...]


- Retrieve all recipes with several filters:

  - Request: *GET /api/recipes?types=Dessert&categories=Vegan&preparationTime=30*

  - Response: 200 OK, [Recipe1, Recipe8, ...]
</details>

<details>
<summary>Get recipes by search phrase in the name</summary>
<br/>

```GET /api/recipes/search```

- Search for recipes that match a search phrase:

  - Request: *GET /api/recipes/search?searchPhrase=pasta*

  - Response: 200 OK, [PastaInNameRecipe1, PastaInNameRecipe2, ...]
</details>

<details>
<summary>Get recipe by ID</summary>
<br/>

```GET /api/recipes/{id}```

- Retrieve a single recipe by its ID:

  - Request: *GET /api/recipes/643185e3187bd08e12d63760*

  - Response: 200 OK, Recipe643185e3187bd08e12d63760

</details>

<details>
<summary>Get PDF file from recipe ID</summary>
<br/>

```GET /api/recipes/{id}/pdf```

- Generate a PDF of a single recipe by its ID:

  - Request: *GET /api/recipes/643185e3187bd08e12d63760/pdf*

  - Response: 200 OK, Recipe643185e3187bd08e12d63760.pdf

</details>

<details>
<summary>Create a new recipe</summary>
<br/>

```POST /api/recipes```

- Create a new recipe:

  - Request: *POST /api/recipes* with JSON body representing the new recipe:
  
```
Content-Type: application/json

{
  "name": "Some name here",
  "imageURL": "Some image URL",
  "images": [
    {
      "id": "647dd0c9aef72269c99925c8",
      "name": "image_name.jpg",
      "type": "image/jpeg",
      "imageData": "base64-image-data"
    }
  ],
  "ingredients": [
    {
      "name": "egg",
      "quantity": "1"
    },
    {
      "name": "bread",
      "quantity": "2"
    }
  ],
  "categories": [
    "meat",
    "rice"
  ],
  "types": [
    "Breakfast",
    "Snack"
  ],
  "steps": [
    "1. Qwerty prepare the ingredients",
    "2. Drop salt and pepper"
  ],
  "preparationTime": 20
}
```
  - Response: 201 Created
</details>

<details>
<summary>Update the recipe by ID</summary>
<br/>

```PUT /api/recipes/{id}```

- Update an existing recipe by its ID:

  - Request: *PUT /api/recipes/643185e3187bd08e12d63760* with JSON body representing the updated recipe:

```
Content-Type: application/json

{
  "name": "HEHEHEHE",
  "imageURL": "Some image URL",
  "ingredients": [
    {
      "name": "egg",
      "quantity": "1"
    }
  ],
  "categories": [
    "meat",
    "rice"
  ],
  "types": [
    "Breakfast",
    "Snack"
  ],
  "steps": [
    "1. Qwerty prepare the ingredients",
    "2. Drop salt and pepper"
  ],
  "preparationTime": 20
}
```

  - Response: 204 No Content
</details>

<details>
<summary>Delete recipe by ID</summary>
<br/>

```DELETE /api/recipes/{id}```

- Delete an existing recipe by its ID:

  - Request: *DELETE /api/recipes/643185e3187bd08e12d63760*

  - Response: 204 No Content

</details>

<br/>
<br/>

<details>
<summary>Register a New Account</summary>
<br/>
  
```POST /api/auth/register```

- Register new user:

- Request:

```
Content-Type: application/json

{
  "username": "testUser",
  "email": "testUser@gmail.com",
  "password": "testUser"
}
```

- Response:

```
{
  "message": "User registered successfully!"
}
```

OR

```
{
  "message": "Error: Username is already taken!"
}
```
</details>

<details>
<summary>Log in to existing account</summary>
<br/>

```POST /api/auth/login```

- Log in as a user:

- Request:

```
Content-Type: application/json

{
  "username": "testUser",
  "password": "testPassword"
}
```

- Response:

```
{
    "id": "646e6fd6007fa9374f8336d0",
    "username": "testUser",
    "email": "testuser@gmail.com",
    "roles": [
        "ROLE_USER"
    ]
}
```
</details>

<br/>
<br/>

<details>
<summary>Get User Profile</summary>
<br/>

```GET /api/user/me```

- Retrieve information about currently authenticated user:

  - Request: *GET /api/user/me*

  - Response: 200 OK, UserInfo

</details>

<details>
<summary>Get User Recipes</summary>
<br/>

```GET /api/user/me/recipes```

- Retrieve recipes created by authentificated user:

  - Request: *GET /api/user/me/recipes*

  - Response: 200 OK, [Recipe1, Recipe2, ...]

</details>

<details>
<summary>Get User's Favorite Recipes</summary>
<br/>

```GET /api/user/me/favourites```

- Retrieve favorite recipes of the authenticated user:

  - Request: *GET /api/user/me/favourites*

  - Response: 200 OK, [Recipe1, Recipe2, ...]

</details>

<details>
<summary>Like recipe</summary>
<br/>

```PUT /api/user/like/{recipeID}```

- Like a recipe by its ID for the authenticated user:

  - Request: *PUT /api/user/like/{recipeID}*

  - Response: 200 OK

</details>

<details>
<summary>Unlike recipe</summary>
<br/>

```DELETE /api/user/unlike/{recipeID}```

- Unlike a recipe by its ID for the authenticated user:

  - Request: *DELETE /api/user/unlike/{recipeID}*

  - Response: 200 OK

</details>