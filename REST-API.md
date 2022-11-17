# About the REST API

Currently, there is only one REST endpoint named `/recipes`. It is used to GET, POST, PUT or DELETE recipes. For more information, consult our current OpenAPI-Specification: 

```yaml
openapi: "3.0.0"
info:
    version: "NEW-MVP"
    title: "Meal-Tiger"
    description: Recipe Website

paths:
    /recipes:
        get:
            summary: Gets all recipes from database paginated and sorted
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
                  name: page.
                  schema:
                      type: integer
                  required: false
                  description: defines which page shall be returned
            responses:
                "200":
                    description: If no other maximum is defined, the first 3 recipes stored in database sorted by title are returned.
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/RecipePaginationMap"
                404:
                    description: No recipes found
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
                500:
                    description: Unexpected error
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
        post:
            summary: Add a recipe
            requestBody:
                required: true
                content:
                    application/json:
                        schema:
                            $ref: "#/components/schemas/Recipe"
            responses:
                "200":
                    description: Recipe successfully added
                "500":
                    description: Unexpected error
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
    /recipes/{recipeId}:
        parameters:
            - name: recipeId
              description: The unique identifier of the recipe
              required: true
              in: path
              schema:
                  $ref: "#/components/schemas/recipeId"
        get:
            summary: Read a recipe
            responses:
                "200":
                    description: The recipe corresponding to the provided `recipeId`
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Recipe"
                404:
                    description: No recipe found for the provided `recipeId`
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
                500:
                    description: Unexpected error
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
        put:
            summary: Edit a recipe
            requestBody:
                required: true
                content:
                    application/json:
                        schema:
                            $ref: "#/components/schemas/Recipe"
            responses:
                "200":
                    description: Recipe successfully added
                "500":
                    description: Unexpected error
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
        delete:
            summary: Delete a recipe
            responses:
                "200":
                    description: Recipe deleted successfully
                "500":
                    description: Unexpected error
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/Error"
components:
    schemas:
        recipeId:
            description: The unique identifier of a recipe
            type: integer
        Recipe:
            type: object
            required:
                - title
                - ingredients
                - description
                - difficulty
                - rating
                - time
            properties:
                id:
                    $ref: "#/components/schemas/recipeId"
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
                rating:
                    type: number
                    minimum: 1
                    maximum: 5
                time:
                    type: integer
                    minimum: 1
        RecipePaginationMap:
            description: Map that contains paginated results
            type: object
            properties: 
                recipes: 
                    type: array
                    items: 
                        $ref: "#/components/schemas/Recipe"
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
        Error:
            type: object
            required:
                - message
            properties:
                message:
                    description: A human readable error message
                    type: string
```