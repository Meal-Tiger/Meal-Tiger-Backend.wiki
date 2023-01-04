# What is this?

Meal-Tiger was made for a uni project for the module "Software Development 3" in the third semester of the course "BSc Medieninformatik" (engl.: "Computer Science and Media") at [Hochschule der Medien / Stuttgart Media University](https://www.hdm-stuttgart.de/).
This is a wiki page dedicated to information needed for the submission of this project.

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

We have two GitHub Action workflow implemented. These are the following:

## Java CI with maven [maven.yml]

This GitHub Action Workflow builds our project after every push and whenever a pull request is created or updated. This way, it is guaranteed that our project can always be built and works as intended.

## Docker Image Automation [docker.yml]

This GitHub Action Workflow automatically builds our project and creates a container image from it to deploy it in a container environment (i.e. Docker or Podman). This workflow is only run when pull requests are merged into main or development. 

These two independent container images can be pulled from the following URIs:

- development: `ghcr.io/meal-tiger/meal-tiger-backend:development` 
- main: `ghcr.io/meal-tiger/meal-tiger-backend:main`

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


