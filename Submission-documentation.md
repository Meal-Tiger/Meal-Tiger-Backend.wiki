# What is this?

Meal-Tiger was made for a uni project for the module "Software Development 3" in the third semester of the course "BSc Medieninformatik" (engl.: "Computer Science and Media") at [Hochschule der Medien / Stuttgart Media University](https://www.hdm-stuttgart.de/).
This is a wiki page dedicated to information needed for the submission of this project.

# Requirements

Before we started with our project, we decided on some requirements (german: "Anforderungen") we wanted to implement. Afterwards, we categorized them into the following categories:

- Basic requirements (german: "Fachliche Anforderungen", we didn't find a better english translation...)
- Technical requirements (german: "technische Anforderungen")
- Non-Functional requirements (german: "nicht-funktionale Anforderungen"

## 1. Basic requirements

1. Recipe Overview
2. View recipes
3. Add recipes
4. Search recipes
5. Easy configuration

## 2. Technical requirements

1. Separated front- and backend 
2. REST-API with Spring Boot
3. NoSQL-Database (MongoDB)
4. YAML-Configuration using SnakeYAML (implements 1.5.)
5. Docker Containerization
6. Environment variabel support (implements 1.5.)

## 3. Non-functional requirements

1. accessible colors
2. logging using SLF4J in the backend

The vagueness of these requirements was on-purpose as we were unsure about our technology choices because we never worked with Spring nor Spring Boot and haven't had much experience in React. Nonetheless, we are proud to say that we did implement all our initial requirements and even added features on the going, such as User Management through OIDC (which we already thought of implementing when we began, but left out to not overwhelm ourselves).

# Git workflow

We decided to go for the git flow principle. So, our typical workflow looks like this:

## 1. Create an issue

Issues can vary through their labels. We created the following labels:
- Bug Labels (Triage pending, Low, Medium, High, Urgent): Bugs that need to be fixed - they are classified, varying on their severity
- Chore Label: Chores that need to be done but are not related to a bug, a feature or any other function of the product. Example: Unit Testing, Integration Testing, etc.
- Documentation: Something that needs to be documented.
- HOTFIX: An issue that is so severe that it has to be dealt with immediately
- Won't fix: This only is applied if an issue already exists, but is not of high interest or just unnecessary for the project outcome.
- Suspended: Issues that are dealt with when needed.
- Enhancement: Enhancement of an existing feature
- Feature: New feature
- Invalid: An issue can be marked as invalid if it is not applicable. Example: Bug that cannot be reproduced or that is expected behavior.
The following labels are not intended to be used in our normal workflow:
- Question: Intended to be used by people not involved in our project having questions about it.

## 2. Create a new branch and link it to the issue

Branches can be either created through the GitHub issue menu or created locally and linked through the GitHub issue menu later on.

### Branch types:
- main: The main branch is our production-ready branch. Everything that is on main should be stable so that everyone can use it according to the instructions found in the wiki and the readme file.
- development: This branch is used for the current development status. Everything on this branch should work perfectly fine, however it may not be as thoroughly tested as code on the main branch.
- feature branches: These branches are the only branches that are not marked by a signal keyword. They are dedicated to be used for implementing new features or solve bugs. They may only be merged into the development branch
- release branches: release branches are branches on which a new release is prepared. Only minor changes to the codebase should be made there, preferably none. Also, this is the only branch where the CHANGELOG.md and README.md is updated. Also, the version in pom.xml should be updated.
- hotfix branches: in an ideal world these wouldn't have to exist. But mistakes happen... every once in a while a major bug sneaks either into a release branch or even the main branch. These bugs can be fixed through hotfix branches.

## 3. Pull request

Once the issue is resolved within its linked branch, one can open a pull request. In this pull request they should outline, what they have done and preferably even, how. Also, they should designate a reviewer. Only if at least one person agrees to a pull request, it can be merged.
Now, the discussion may start inside the pull request's thread. When everyone agrees, the branch is merged into the development branch.

## 4. Delete feature branch

To tidy up after merging a branch into development, the feature branch is always deleted after a pull request is merged.

## Release a new version

As mentioned before a release branch is used for that. To document the release process, a release pull request is opened. Once a release is deemed to be ready, it is merged into main. Also, all changes on the release branch are merged into development afterwards.
Release branches are not deleted, so that they are still available for testing out / using older versions of out application.
However, we also create tags and github releases with ready-made jar-packages.

# CI/CD

## Backend

We have two GitHub Action workflow implemented. These are the following:

### Java CI with maven [maven.yml]

This GitHub Action Workflow builds our project after every push and whenever a pull request is created or updated. This way, it is guaranteed that our project can always be built and works as intended.

### Docker Image Automation [docker.yml]

This GitHub Action Workflow automatically builds our project and creates a container image from it to deploy it in a container environment (i.e. Docker or Podman). This workflow is only run when pull requests are merged into main or development. 

These two independent container images can be pulled from the following URIs:

- development: `ghcr.io/meal-tiger/meal-tiger-backend:development` 
- main: `ghcr.io/meal-tiger/meal-tiger-backend:main`

## Frontend

In the frontend repository we used to GitHub Actions workflows. 

### Build automation [build.yml]

This workflow automatically builds a docker image of the frontend. Usage is similar to backend. More info in frontend wiki.

### Test automation [test.yml]

This workflow automatically tests the code using ESLint and our component tests.

# Clean Code

We adhered to the SOLID principles in all of our object-oriented code (i.e. the backend; we tried to adhere to their basic idea wherever possible in the frontend code as well, but there are limitations to implementing the aspects of SOLID other than "Single responsibility" and the "Open-closed principle"). One can see this in our separation of view and controller in the "com.mealtiger.backend.rest"-package, the consequent encapsulation and the use of interfaces wherever reasonable. 

# Documentation

Almost every aspect of our application(s) is documented. However, they can all be found in their distinct places:

- Backend setup and configuration: This GitHub-Wiki
- Frontend setup and configuration: GitHub-Wiki in the [Frontend-Repository](https://github.com/Meal-Tiger/Meal-Tiger-Frontend)
- API Documentation: This GitHub-Wiki and [Swagger](https://docs.meal-tiger.knoepfle.dev)
- Changelogs: The respective repository
- Releases: Release category of each repository and through the GitHub container registry
- Comments: Within the code and through generating the javadocs
- Submission documentation: This GitHub-Wiki-Page

# Build Management

## Backend

We used maven as our build management system. 

### Building

Our application can be built as a (layered) JAR-File, which can be retrieved by running `mvn package --file pom.xml` in the repository root. However, the recommended way of using our application is through a (docker) container. An image can be built through the provided Dockerfile. One could also build such an image through the command `mvn spring-boot:build-image`, however this method proved to be a bit buggy and to not work with Podman, so we decided to provide a Dockerfile which should work for every docker-compatible system.

## Frontend

We used npm for build management. How to run and build the frontend application is descriped in the Frontend-Repository's wiki and README file.

# Testing

## Backend

We also used maven to control our testing. There are a few commands to run our tests and/or get informations about them.

- Running unit tests: `mvn test`
- Running integration tests: `mvn failsafe:integration-test`
- Running all tests: `mvn verify`
- Getting jacoco code coverage report: `mvn test jacoco:report` or `mvn failsafe:integration-test jacoco:report`, respectively

Note: For integration testing you need to have a mongodb and an oidc authentication provider configured.

### Test coverage

We tried to maximize test coverage (of course without sacrificing test thoroughness). However, there were some obstacles in the way:

1. Our configuration solution, which we had to mock multiple times. However, due to the sheer massive amount of configuration parameter combinations it was unfeasible to test all of them.
2. Spring Framework: Oftentimes, it was really hard to mock all components Spring is managing to test our code independently.

Nonetheless, we achieved a - what we would call - acceptable unit test coverage of aroung 80-90% on model and controller. When we add unit tests to the equation, this number rises a bit more. However, we decided that some methods were either unfeasible to be tested (e.g. the various configuration parameters of the image conversion functionality) or unnecessary to test (e.g. the CORS configuration, the authentication configuration or getter- and setter-methods) as any unit test on these methods would result in poorly maintainable tests that would hinder additions to these methods and classes. 

## Frontend

We used JEST and the React testing library for testing our components. How these tests can be run is documented in the Frontend-Repository's wiki.

### Details

All tests are located in the \_\_tests__ directory. Almost every component is tested. Although, we didn't focus on component tests in the frontend as much as we did focus on unit and integration tests in the backend, we tried to test almost all components at least superficially just to know whenever something breaks.

# UI

All requests to the backend are executed asynchronously via fetch API and rendered upon receiving the server response.
For this purpose, asynchronous functions for data exchange with the backend are defined in the API wrapper.
These functions are used in React hooks developed for the project.

## Example:

```javascript
export async function getUser() {
	let res = await fetch(`${api_url}/user`, {
		headers: {
			'Authorization': `Bearer ${await getAccessToken()}`
		}
	});
	let error = null;
	let data = null;
	if (!res.ok) {
		error = await createError(res);
		data = getAnonUser(0);
	}
	else data = await res.json();

	return [data, error];
}

export function useGetUser(){
	const [error, setError] = useState(null);
	const [data, setData] = useState(null);

	useEffect(() => {
		getUser().then(([data, error]) => {
			setData(data);
			setError(error);
		});
	}, []);

	return [data, error];
}
```

# API Decisions

The API documentation can be found on the REST API page in this wiki.
However, we want to elaborate our decisions about the API.

We chose to use a synchronous API because it fits our use-case better in many ways:
- We need reliable answers from the server
- We do not have a real-time application like a game that needs as many updates as possible

Now, the choices that were up to decide pretty much were:
Do we use GraphQL, REST or SOAP?

GraphQL was not an option as we already decided to use Spring whose GraphQL implementation reached stable status only in May 2022. Thus, there are not too many resources online about it.

We decided againt SOAP as it is regarded outdated in some circles and because we wanted to work on some more up to date technologies like JSON, JWT, OIDC and well, REST.

# Architecture

## Architectural Decisions

The first and biggest architectural decision was how we would want to relate the front- and backend with each other. 

We opted for a stack-based architecture. That was just the most logical option for a single-page application that has to communicate with a database via a REST-API. However, later on we decided to use OpenID Connect for authentication purposes. This changed things a little. As both the frontend and the backend would communicate with the Authentication Provider, it broke our original idea of having a purely stack-based architectur. We even thought of tunneling the authentication provider through our backend - just to be stack-based. But we soon realized that was not a great idea as it would introduce latency (although not too much) and would make it way more complicated to understand what is going on (and it would in some way even break with the DRY-principle). And last but not least, it wouldn't even benefit the functionality of the project.

So, we decided to ditch our stack-based approach and go for a hybrid where we'd complement our stack-based application with the external authentication provider on the side:

![Stack-Based architecture of frontend, backend, mongoDB - complemented by the Keycloak Authentication Provider and its postgresql-database on the side](https://user-images.githubusercontent.com/44505808/215535088-8187d86a-a8a4-4554-8c8f-91b94d7942a9.png)

Note: Although technically every OpenID Connect Provider is compatible with our application, we decided to display this sample configuration with a Keycloak Authentication Provider as this is the configuration we use on our own development system.

## Backend architecture

### Package Overview (without relations for better readability)

![Packages](https://user-images.githubusercontent.com/44505808/219504382-79b2ecaa-739a-4ad6-98f0-e28858943e79.png)

### Class Diagram

Note: Open the diagram in a new tab to get a better view of it...

![Class Diagram](https://user-images.githubusercontent.com/44505808/218509486-1e7bee8a-f8e9-4631-b7c7-8d4afb795480.svg)

### Image Processing

For image processing we used a factory pattern. The ImageAdapter Interface is implemented by each adapter implementing a different image format. Once implemented they can be constructed though the ImageAdapterFactory. However, as we use the Spring Framework we don't call the Factory nor its methods ourselves but rather tell Spring how to construct the beans itself. We explain how that works down below.

![ImageIO Class Diagram](https://user-images.githubusercontent.com/44505808/219455124-d03c521e-b6d7-4cf7-86d9-6830e38abc5f.png)

### Request - Response Interfaces

To conveniently construct the different DTOs for our database objects, we decided to implement interfaces which declare methods that convert one object into another one. We could have done that through the Converter-scheme Spring uses (as seen in the [com.mealtiger.backend.authentication.CustomJwtAuthenticationConverter](https://github.com/Meal-Tiger/Meal-Tiger-Backend/blob/main/src/main/java/com/mealtiger/backend/authentication/CustomJwtAuthenticationConverter.java) class) but decided for a more vanilla java style as it would provide more ease of use and would be more expandable later on.

![Model Interfaces Class Diagram](https://user-images.githubusercontent.com/44505808/219455167-a0d26517-334c-4462-88cd-a2fb51b3d84a.png)

## Frontend architecture

Because the frontend is written in React (which uses functional components when using modern patterns), a class diagram would be pretty useless and complicated. 
Therefore, we'll provide a textual description of the relations in the frontend:

We always just declared one component per javascript-file. On one hand, this makes for a better overview over the existing components but also  makes it way easier to reuse components ("modules") when needed. The entry point for the frontend application is the index.js file. It refers to the App.js file which includes a BrowserRouter with all our routes and the corresponding components. These are:

- / for the recipe overview
- /imprint for the imprint
- /privacy for the privacy page
- /page/:page for viewing different pages of recipes
- /recipe/:recipeId for viewing a recipe in detail
- /recipe/:recipeId/edit for editing a recipe
- /search/:query/page/:page for searching all recipes
- /add-recipe for adding recipes
- /my-recipes for looking up all recipes of the logged in user
- /my-images for looking up all images of the logged in user
- /profile for viewing the profile of the logged in user

### Modules

We used the term modules for any components and functions we might want to reuse more than once. These are:

- Difficulty for the difficulty display using the burger logo
- ErrorBoundary for error handling within defined boundaries (the only component implemented as a class)
- Modal for displaying error message or informational popups
- Pagination for the page number ribbon on the bottom of paginated results
- Throbber for the throbber used all over the application
- api.js for all React Hooks regarding API access
- events.js for defining events that span the complete application
- oidc.js for every call going out to the OIDC Authentication Provider and managing the login status

### Components

Besides the modules there are components that are intended to only be used for one specific usecase. These are:

- Navbar
    - Dropdown for the dropdown element
    - Searchbar
    - Usermenu which defines all items displayed in the dropdown element
- Profile
    - ProfileImageInput for the selection of images
- RecipeEditor
    - IngredientsContainerEditable for the selection of ingredients
- RecipeFullView for viewing recipes in detail
    - ImageSlider for the display of the images of a recipe
    - RatingEditor for editing and submitting ratings
    - RatingSection for displaying ratings
    - RecipeDescription for displaying the recipe description
- RecipeOverview to view multiple recipes
    - RecipeCard for displaying a single recipe
- UserImages for displaying a user's images (my-images)
- UserRecipes for displaying a user's recipes (my-recipes)

# The Spring Framework and Spring Boot

We chose to use the Spring Framework in combination with Spring Boot, because we wanted to continue using Java as that is the programming language we were most comfortable with. Also, Spring is widely used in enterprise environment - so, it could also benefit ourselves learning about it.

## What is the difference between the Spring Framework and Spring Boot?

Spring Boot is just a dependency management solution. That way, one does not need to fiddle around with too many dependencies. Also, Spring Boot Projects can be quickly started using the [Spring Initializr](https://start.spring.io/).
However, the Spring Framework is a jack of all trades - so to say. It integrates many different use-cases and makes it incredibly convenient to work with it. However, in our experience it has a steep learning curve when one has only learned about vanilla java - it is almost like learning a completely new language.

## Dependency injection in Spring

Normally, when building an application in Java you link your components through measures of OOP. To some extend that is also the case with Spring - and it by no means prohibits using it that way. However, when using Spring, it does that for you. You just need to define so-called Beans. Beans are classes annotated with either the Component, or Service annotation. They are automatically scanned for by Spring and loaded into the Application Context. Whenever one is needed it is automatically injected into a field annotated with the Autowired annotation or into a constructor of another Bean. This is also call IoC (Inversion of Control).

### Factories with Dependency Injection

The factory pattern is widely used in OOP. Spring also has a way of handling factories - through FactoryBeans. These are tightly defined classes that need to implement the FactoryBean interface. The FactoryBean interface defines three methods: The getObject method - which returns the object constructed by the factory, the getObjectType method - which returns the constructed objects' type and the isSingleton method which defines whether Spring should only construct the constructed objects' once. The Beans can then be defined in a Configuration-class or in a XML-Configuration file.

In our project we used such a factory in the com.mealtiger.backend.imageio package.

# Persistence and Database Integration

To persist our data, we opted to use mongoDB. This goes inline with our other decision to opt for more modern solutions.
MongoDB is a document based database, so its workings are not too different from a object oriented programming language. This means, that something like ORM (Object-Relational Mapping) is not really needed - or at least not such sophisticated measures. 

To integrate the database in our application we used the package spring-data-mongodb. It aims to provide a similar experience to regular JPA Repositories found in other Spring Database Packages. 

## How does it work?

Springs way of dealing with the mongo database is pretty straight forward. However, it is not really easy to understand for "normal" Java developers. Firstly, we needed to tell Spring how to access the database. Therefore, we implemented the Bean MongoClientConfiguration. It is also possible to define everything inside this class through the application.properties file Spring normally uses to configure its application. But as we opted to create our own configuration service, we also decided to implement all these configuration beans in code.

Once the configuration is done and the package where the mongoDB Repositories reside in is defined through the EnableMongoRepositories annotation, one may create the repositories in this package. The "new" thing for every "normal" Java developer at this point is that we do not declare a class but rather an interface. But how does that work?

### Repositories

Well, Spring is so kind to automatically implement the repository method at runtime. This repository is then injected either into fields annotated with the Autowired annotation or through the constructor of a bean. But that's not all - we can also define methods inside the repository that should be implemented through Spring at runtime. This is how we added the methods "findRecipesByTitleContainingIgnoreCase" and "findRecipesByTitleContaining". Spring knows what to do with these definitions to their rather cryptic names. The syntax for those names is tightly outlined in Spring's documentation (See: [Spring Data Repositories Documentation](https://docs.spring.io/spring-data/mongodb/docs/current/reference/html/#repositories.query-methods.details)). Whenever Spring "sees" such a method in the repository interface, it creates the needed mongoDB CRUD queries (See: https://www.mongodb.com/docs/manual/crud/). But how does Spring know how these documents will look like?

### Documents

Therefore, one needs to implement a class outlining the way such a mongoDB document should look like. Such a class must be annotated by the Document annotation which also defines in which collection the document goes. MongoDB collections are analog to tables in relational databases. The Id annotation then defines the Id of the document. With the Indexed annotation one can define an index for the document - with similar effect to indexes in relational databases.

### Repositories and documents in our project

Our documents are defined within the package com.mealtiger.backend.database.model, while our repositories are defined in the package com.mealtiger.backend.database.repository.

# Known Issues

## Backend

- Image Conversion is a bit slow (especially true for reading and writing lossy webp images) - we have not found a way to improve it significantly (however we managed to get the time down by about 50% through our optimizations)
- Not all possible errors have valid error messages.

## Frontend

- We couldn't uniformly decide on a way to do the pagination indicators on the bottom of some pages. Therefore, there still remains an issue for that in the frontend repository. [Meal-Tiger-Frontend#221](https://github.com/Meal-Tiger/Meal-Tiger-Frontend/issues/221)
- The headings are not in order. This is a problem for Search Engine Optimization, so it was not a problem of priority for us. The issue still remains in the frontend repository. [Meal-Tiger-Frontend#286](https://github.com/Meal-Tiger/Meal-Tiger-Frontend/issues/286)

# Features we could not finish in time

## Backend

- The Administration feature ("Users with the admin role can do anything") isn't implemented for the RatingAPI and UserAPI.

## Frontend

- The Administration feature isn't implemented at all. I.e. an admin has to use the raw API to administrate recipes and images. However, they can use the RecipeEditor through the /recipe/:recipeId/edit path.
- Ratings cannot be deleted, just added and edited

# Reflection

## Backend

### Spring / Spring Boot

We probably would have been better of if we didn't use Spring and Spring Boot. Becoming acquainted with Spring took a long time and we could have worked more efficiently if we just used plain java.

### Image optimization

Image Optimization is not something one wants to do in Java. 

It was really hard to find feasible libraries for what we wanted to achieve and it still isn't perfect (see: Known Issues). This is on one hand due to the lack of WebP support in most libraries and on the other hand it is due to the absence of good documentation for the solutions we did find (i.e. ImageIO and Scrimage). 

However, there are commercial solutions that would have sufficed with what we wanted to do (see: [JDeli](https://www.idrsolutions.com/jdeli/)) - but these were not feasible to us due to our open source approach and due to the atrociously high price tag (at least for a few CS students doing a uni project) on some solutions.

## Frontend

### Git flow

Due to communication issues, we didn't properly adhere to our Git workflow. As soon as we noticed the problem, we discussed and solved it. So, the latest contributions should all be adhering the described Git workflow. We also decided to activate certain branch protections on our Frontend repository and prohibited some action that way.

### CSS

Until the latest release, GitHub itself classified our Frontend project as a "CSS-Project". That pretty much sums up how much work went into coding and how much work went into tediously styling the website due to the lack of features in vanilla css. In the future, we might look into using CSS Preprocessors such as Sass or even complete frameworks such as TailwindCSS or Bootstrap.

### Dependency on Backend

The strong dependency on the backend prohibited parallel development to a certain degree. We might look into defining more granular milestones in order to better work together between teams.

