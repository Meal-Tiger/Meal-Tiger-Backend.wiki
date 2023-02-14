As of version 2.0.0, our API supports adding, removing and editing recipes through the '/recipes' endpoint. Images can be uploaded or deleted on the '/images' endpoint and user information can be gathered from the '/user' endpoint. For more information, consult our current OpenAPI-Specification:

```yaml
openapi: 3.0.0
info:
  version: 2.0.0
  title: Meal-Tiger
  description: API for the Meal-Tiger Recipe Website
  license:
    name: GNU Public License v3.0
    url: 'https://github.com/Meal-Tiger/Meal-Tiger-Backend/blob/main/LICENSE'
  contact:
    name: Lucca Greschner
    email: lg088@hdm-stuttgart.de
servers:
  - url: 'https://api.meal-tiger.knoepfle.dev'
paths:
  /recipes:
    get:
      tags:
        - recipes
      description: Gets all recipes from database paginated and sorted
      operationId: getAllRecipes
      parameters:
        - in: query
          name: q
          schema:
            type: string
          required: false
          description: search query for search in title
        - in: query
          name: sort
          schema:
            type: string
            enum:
              - title
              - rating
              - difficulty
              - description
              - time
          required: false
          description: defines whether the result shall be sorted by a certain element
        - in: query
          name: size
          schema:
            type: integer
          required: false
          description: defines maximum items per page.
        - in: query
          name: page
          schema:
            type: integer
          required: false
          description: defines which page shall be returned
      responses:
        '200':
          description: >-
            If no other maximum is defined, the first 3 recipes stored in
            database sorted by title are returned.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecipePaginationMap'
        '404':
          description: No recipes found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    post:
      description: Add a recipe
      operationId: postRecipe
      tags:
        - recipes
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecipeRequest'
      responses:
        '201':
          description: Recipe successfully added
          headers:
            Location:
              schema:
                type: string
                format: uri
              description: URI to the newly created resource
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecipeResponse'
        '400':
          description: Invalid format
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '401':
          description: User is not logged in
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/recipes/{recipeId}':
    parameters:
      - name: recipeId
        description: The unique identifier of the recipe
        required: true
        in: path
        schema:
          $ref: '#/components/schemas/RecipeId'
    get:
      description: Read a recipe
      operationId: getSingleRecipe
      tags:
        - recipes
      responses:
        '200':
          description: The recipe corresponding to the provided `recipeId`
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecipeResponse'
        '404':
          description: No recipe found for the provided `recipeId`
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    put:
      description: Edit a recipe
      operationId: editRecipe
      tags:
        - recipes
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecipeRequest'
      responses:
        '200':
          description: Recipe successfully edited
        '400':
          description: Invalid format
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to edit this resource
        '404':
          description: Recipe to edit does not exist
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    delete:
      description: Delete a recipe
      operationId: deleteRecipe
      tags:
        - recipes
      security:
        - OpenID: []
      responses:
        '204':
          description: Recipe deleted successfully
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to edit this resource
        '404':
          description: Recipe to be deleted does not exist
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/recipes/{recipeId}/rating':
    parameters:
      - name: recipeId
        description: The unique identifier of the recipe
        required: true
        in: path
        schema:
          $ref: '#/components/schemas/RecipeId'
    get:
      description: Get average rating for recipe
      operationId: getAverageRating
      tags:
        - recipes
      responses:
        '200':
          description: Getting average rating was successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AverageRating'
        '404':
          description: Recipe was not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/recipes/{recipeId}/ratings':
    parameters:
      - name: recipeId
        description: The unique identifier of the recipe
        required: true
        in: path
        schema:
          $ref: '#/components/schemas/RecipeId'
    get:
      description: Get all ratings for recipe
      operationId: getRatings
      parameters:
        - in: query
          name: size
          schema:
            type: integer
          required: false
          description: defines maximum items per page.
        - in: query
          name: page
          schema:
            type: integer
          required: false
          description: defines which page shall be returned
      tags:
        - recipes
      responses:
        '200':
          description: Getting ratings was successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RatingPaginationMap'
        '404':
          description: No ratings for this recipe yet
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    post:
      description: Create new rating
      operationId: addRating
      tags:
        - recipes
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RatingRequest'
      responses:
        '201':
          description: Rating was successfully created
          headers:
            Location:
              schema:
                type: string
                format: uri
              description: URI to the newly created resource
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RatingResponse'
        '400':
          description: Rating was of wrong type
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to add this resource - i.e. it is his own recipe
        '404':
          description: Recipe to add the rating to does not exist
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    put:
      description: Edit own rating
      operationId: editRating
      tags:
        - recipes
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RatingRequest'
      responses:
        '200':
          description: Rating successfully edited
        '201':
          description: Rating did not exist, but was created instead
          headers:
            Location:
              schema:
                type: string
                format: uri
              description: URI to the newly created resource
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RatingResponse'
        '400':
          description: Invalid format
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to edit this resource - i.e. it is his own recipe
        '404':
          description: Recipe to add the rating to does not exist
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    delete:
      description: Delete own rating
      operationId: deleteRating
      tags:
        - recipes
      security:
        - OpenID: []
      responses:
        '204':
          description: Rating deleted successfully
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to edit this resource - i.e. it is not his own rating
        '404':
          description: Recipe to be deleted does not exist
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/ratings/{RatingId}':
    parameters:
      - name: RatingId
        description: The unique identifier of the rating
        required: true
        in: path
        schema:
          $ref: '#/components/schemas/RatingId'
    get:
      description: Get a single specific rating
      operationId: getRating
      tags:
        - recipes
      security:
        - OpenID: []
      responses:
        '200':
          description: Rating successfully fetched
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RatingResponse'
        '404':
          description: Rating was not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /image:
    post:
      description: Add a single image to be added to a recipe
      operationId: postImage
      tags:
        - images
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary  
      responses:
        '201':
          description: Image uploaded successfully
          headers:
            Location:
              schema:
                type: string
                format: uri
              description: URI to the newly created resource
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImageId'
        '400':
          description: Unsupported image format
        '401':
          description: User is not logged in
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /images:
    post:
      description: Add multiple images to be added to a recipe
      operationId: postMultipleImages
      tags:
        - images
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                files:
                  type: array
                  items:
                    type: string
                    format: binary
      responses:
        '201':
          description: Images uploaded successfully
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ImageId'
        '400':
          description: Unsupported image format
        '401':
          description: User is not logged in
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/image/{ImageId}':
    parameters:
      - name: ImageId
        description: The unique identifier of the image
        required: true
        in: path
        schema:
          $ref: '#/components/schemas/ImageId'
    get:
      description: Get a image by its id
      operationId: getImage
      tags:
        - images
      responses:
        '200':
          description: Image successfully fetched
          content:
            image/*:
              schema:
                $ref: '#/components/schemas/Image'
        '404':
          description: Image was not found
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    delete:
      description: Request an image to be deleted
      operationId: deleteImage
      tags:
        - images
      security:
        - OpenID: []
      responses:
        '204':
          description: Image deleted successfully
        '401':
          description: User is not logged in
        '403':
          description: User does not have the right to edit this resource
        '404':
          description: Image not found
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /user:
    get:
      description: Get informations about own account
      operationId: getOwnUserInformation
      tags:
        - user
      security:
        - OpenID: []
      responses:
        '200':
          description: User Information successfully retrieved
          content:
            application/json:
              schema: 
                $ref: '#/components/schemas/UserInformationResponse'
        '401':
          description: User is not logged in
        '404':
          description: You do not have a profile yet.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    post:
      description: Create own profile
      operationId: createProfile
      tags:
        - user
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInformationRequest'
      responses:
        '201':
          description: User profile successfully created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserInformationResponse'
        '401':
          description: User is not logged in
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    put:
      description: Edit profile
      operationId: editProfile
      tags:
        - user
      security:
        - OpenID: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInformationRequest'
      responses:
        '201':
          description: Profile was created
          content:
            application/json:
              schema: 
                $ref: '#/components/schemas/UserInformationResponse'
        '204':
          description: Profile successfully edited.
        '401':
          description: User is not logged in
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /user/recipes:
    get:
      parameters:
          - in: query
            name: sort
            schema:
              type: string
              enum:
                - title
                - rating
                - difficulty
                - description
                - time
            required: false
            description: defines whether the result shall be sorted by a certain element
          - in: query
            name: size
            schema:
              type: integer
            required: false
            description: defines maximum items per page.
          - in: query
            name: page
            schema:
              type: integer
            required: false
            description: defines which page shall be returned
      description: Get recipes made by user
      operationId: getOwnRecipes
      tags:
        - user
      security:
        - OpenID: []
      responses:
        '200':
          description: Recipes retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecipePaginationMap'
        '401':
          description: User is not logged in
        '404':
          description: No recipes found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /user/images:
    get:
      description: Get images uploaded by user
      operationId: getOwnImages
      tags:
        - user
      security:
        - OpenID: []
      responses:
        '200':
          description: Images retrieved successfully
          content:
            application/json:
              schema: 
                type: array
                items:
                  $ref: '#/components/schemas/ImageId'
        '401':
          description: User is not logged in
        '404':
          description: No images found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/user/{userId}':
      parameters:
        - name: userId
          description: The unique identifier of the user
          required: true
          in: path
          schema:
            $ref: '#/components/schemas/UserId'
      get:
        parameters:
          - in: query
            name: sort
            schema:
              type: string
              enum:
                - title
                - rating
                - difficulty
                - description
                - time
            required: false
            description: defines whether the result shall be sorted by a certain element
          - in: query
            name: size
            schema:
              type: integer
            required: false
            description: defines maximum items per page.
          - in: query
            name: page
            schema:
              type: integer
            required: false
            description: defines which page shall be returned
        description: Get informations about own account
        operationId: getUserInformation
        tags:
          - user
        responses:
          '200':
            description: User Information successfully retrieved
            content:
              application/json:
                schema: 
                  $ref: '#/components/schemas/UserInformationResponse'
          '404':
            description: User does not exist or does not have a profile yet
            content:
              application/json:
                schema:
                  $ref: '#/components/schemas/Error'
          '500':
            description: Unexpected error
            content:
              application/json:
                schema:
                  $ref: '#/components/schemas/Error'
  '/user/{userId}/recipes':
    parameters:
        - name: userId
          description: The unique identifier of the user
          required: true
          in: path
          schema:
            $ref: '#/components/schemas/UserId'
    get:
      description: Get recipes made by user
      operationId: getUserRecipes
      tags:
        - user
      responses:
        '200':
          description: Recipes retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecipePaginationMap'
        '404':
          description: No recipes found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  '/user/{userId}/images':
    parameters:
        - name: userId
          description: The unique identifier of the user
          required: true
          in: path
          schema:
            $ref: '#/components/schemas/UserId'
    get:
      description: Get images uploaded by user
      operationId: getUserImages
      tags:
        - user
      responses:
        '200':
          description: Images retrieved successfully
          content:
            application/json:
              schema: 
                type: array
                items:
                  $ref: '#/components/schemas/ImageId'
        '404':
          description: No images found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'                
components:
  securitySchemes:
    OpenID:
      type: openIdConnect
      openIdConnectUrl: https://auth.meal-tiger.knoepfle.dev/realms/master/.well-known/openid-configuration
  schemas:
    RecipeId:
      description: The unique identifier of a recipe
      type: string
    RecipeRequest:
      type: object
      required:
        - title
        - ingredients
        - description
        - difficulty
        - time
      properties:
        title:
          type: string
        ingredients:
          type: array
          items:
            type: object
            required:
              - amount
              - unit
              - name
            properties:
              amount:
                type: number
              unit:
                type: string
              name:
                type: string
        description:
          type: string
        difficulty:
          type: number
          minimum: 1
          maximum: 3
        time:
          type: integer
          minimum: 1
        images:
          type: array
          items:
            $ref: '#/components/schemas/ImageId'
    RecipeResponse:
      type: object
      required:
        - id
        - title
        - userId
        - ingredients
        - description
        - difficulty
        - time
        - images
      properties:
        id:
          $ref: '#/components/schemas/RecipeId'
        title:
          type: string
        userId:
          $ref: '#/components/schemas/UserId'
        ingredients:
          type: array
          items:
            type: object
            required:
              - amount
              - unit
              - name
            properties:
              amount:
                type: number
              unit:
                type: string
              name:
                type: string
        description:
          type: string
        difficulty:
          type: number
          minimum: 1
          maximum: 3
        time:
          type: integer
          minimum: 1
        images:
          type: array
          items:
            $ref: '#/components/schemas/ImageId'
    RecipePaginationMap:
      description: Map that contains paginated results
      type: object
      properties:
        recipes:
          type: array
          items:
            $ref: '#/components/schemas/RecipeResponse'
        currentPage:
          type: integer
          minimum: 0
        totalItems:
          type: integer
          minimum: 0
        totalPages:
          type: integer
          minimum: 0
      required:
        - recipes
        - currentPage
        - totalItems
        - totalPages     
    Image:
      type: string
      format: binary
    ImageId:
      description: The unique identifier of an image
      type: string
      format: uuid
    UserId:
      description: The unique identifier of a user
      type: string
      format: uuid
    RatingId:
      description: The unique identifier of a rating
      type: string
      format: uuid
    RatingRequest:
      type: object
      required:
        - ratingValue
      properties:
        ratingValue:
          type: integer
          minimum: 1
          maximum: 5
        comment:
          type: string
    RatingResponse:
      type: object
      required:
        - ratingId
        - ratingValue
        - userId
      properties:
        ratingId:
          $ref: '#/components/schemas/RatingId'
        ratingValue:
          type: integer
          minimum: 1
          maximum: 5
        comment:
          type: string
        userId:
          $ref: '#/components/schemas/UserId'
    AverageRating:
      description: Average rating of a recipe - 0 if no rating is available yet, 1-5 otherwise.
      type: number
      minimum: 0.0
      maximum: 5.0
    RatingPaginationMap:
      description: Map that contains paginated ratings
      type: object
      properties:
        ratings:
          type: array
          items:
            $ref: '#/components/schemas/RatingResponse'
        currentPage:
          type: integer
          minimum: 0
        totalItems:
          type: integer
          minimum: 0
        totalPages:
          type: integer
          minimum: 0
      required:
        - ratings
        - currentPage
        - totalItems
        - totalPages
    UserInformationRequest:
      type: object
      required:
        - username
        - picture
      properties:
        username:
          description: Username of the user
          type: string
        picture:
          $ref: '#/components/schemas/ImageId'
    UserInformationResponse:
      type: object
      required:
        - userId
      properties:
        userId:
          $ref: '#/components/schemas/UserId'
        username:
          description: Username of the user
          type: string
        picture:
          $ref: '#/components/schemas/ImageId'
    Error:
      type: object
      properties:
        timestamp:
          description: A timestamp representing the time the error occured
          type: string
        status: 
          description: Returned HTTP Status Code
          type: integer
        error:
          description: A human readable error message
          type: string
        path:
          description: Path of the requested resource
          type: string
tags:
  - name: recipes
    description: Recipe API
  - name: images
    description: Image API
  - name: user
    description: User API
```