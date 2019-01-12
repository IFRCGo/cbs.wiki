# Contributing with Code

We are constantly looking for engaged contributors to help us with the development of our community based surveillance platform.

Check out the issues labeled [`good first issue`](https://github.com/IFRCGo/cbs/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22), they are good candidates to pick up if you are in the code for the first time.

# Build and Run

Follow the steps below in order to clone, build and run the project. 

### Getting the sources

```
git clone https://github.com/IFRCGo/cbs.git
```

### Prerequisites

- [Git](https://git-scm.com)
- [Node.JS](https://nodejs.org/en/)
  - After installing, update to the newest version of NPM using `npm install npm@latest -g`
- Typescript
  - Install using `npm install -g typescript`
- Angular CLI
  - Install using `npm install -g @angular/cli@latest`)
- [.NET Core 2.1 SDK and runtime](https://www.microsoft.com/net/download/core)
- [Studio3T for MongoDB](https://studio3t.com)
  - MongoDB is used for storage, and we recommend installing Studio3T for MongoDB (previously known as MongoChef) which has cross platform support.
  - Optional, only for informational purposes: For using this with Azure and CosmosDB, there is a write-up [here](https://docs.microsoft.com/en-us/azure/cosmos-db/mongodb-mongochef)
- [Docker Community Edition](https://store.docker.com/search?type=edition&offering=community)
  - Select either [Docker Desktop (Mac)](https://hub.docker.com/editions/community/docker-ce-desktop-mac) or [Docker Desktop (Windows)](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
  - **Note:** If you are running Windows Home edition, Docker Desktop (Windows) will not run (see the [system requirements](https://docs.docker.com/docker-for-windows/install/). In that case we recommend you use [MongoDB Community Server](https://www.mongodb.com/download-center/community) instead, as we only use docker for running MongoDB.
- Code editor / IDE of your choice: 
  - [VSCode](https://code.visualstudio.com/), a free, open source, cross platform editor.
  - [Visual Studio 2017 and Visual Studio for Mac](https://www.visualstudio.com/vs/community/) Community edition can be used for free in open source development.

# Understanding the project structure

CBS has been divided into 5 [bounded contexts](https://github.com/IFRCGo/cbs/blob/master/Documentation/Architecture/bounded_contexts.md) (or projects/modules). Each module is isolated from the others, and the communication between them is event-driven. This means that the module you are working in will process incoming [events](https://github.com/IFRCGo/cbs/blob/master/Documentation/Architecture/events.md) from other modules and emit events for other modules to process. 

## Source code
Each module has its own subfolder in the [Source](https://github.com/IFRCGo/cbs/tree/master/Source) folder, containing a .sln file. Everything you need to build and run the module can be found within the specified folder for said module.   
For example: Everything you need to build and run the "Volunteer Reporting" module, can be found in the [Volunteer Reporting](https://github.com/IFRCGo/cbs/tree/master/Source/VolunteerReporting) folder under Source. 

## Documentation and backlog
In addition to this, each module has its own documentation and its own backlog. The documentation can be found in the [Documentation/Projects](../Projects) folder while the backlog can be found on the [GitHub project page](https://github.com/IFRCGo/cbs/projects).  
For example: The documentation for the "Volunteer Reporting" module can be found in the [Volunteer Reporting](../Projects/Volunteer%20Reporting/index.md) folder. The backlog can be found on the "Volunteer Reporting" [project page](https://github.com/IFRCGo/cbs/projects/4). 

Any issue labeled ["good first issue"](https://github.com/IFRCGo/cbs/labels/good%20first%20issue) will be linked to a project/module so that you will be able to find the source code and documentation for the module as explained above. 

## Next steps

1. Find an issue you want to work on. Issues labeled ["good first issues"](https://github.com/IFRCGo/cbs/labels/good%20first%20issue) are issues that should be relatively easy to get started on without too much background information. 
1. Create a fork. In order to contribute to this project, you will need to [fork](https://help.github.com/articles/fork-a-repo/) this repository.
1. Make changes, test them and ensure the documentation is up to date. All commits SHOULD be related to an [issue](./issues.md) by adding a #{number of issue} to the comment.
1. Synchronize your fork. Keep your fork synchronized with the CBS repository to avoid conflicts, as described [here](https://help.github.com/articles/syncing-a-fork/).
1. Create a pull request. Once your changes are ready, create a [pull request](https://help.github.com/articles/creating-a-pull-request/) and reference the issues you have worked on.