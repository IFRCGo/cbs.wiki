


## <a name="frontend">Frontend</a>
- running it
- developing on it
- links to UI / React dev guidelines
- how it plugs into the proxy (and url)
- how it talks to the backend

### **React build/run instructions from 2019.01.19:**

(This at least applies for Alerts so I write it here for everyone).
To get the frontend running there a few steps now unfortunately:
NB. This needs to be done in a terminal that supports "cp" (Git Bash does so for Windows)
- Go to Source/Navigation/Web.Commons do "npm install"
- Go to Source/Navigation/Web.Nodejs do "npm install"
- Go to Source/..bounded context../Web do "npm install"
- If you get an error saying that it can find a file or directory in a foldername with the word .staging in it delete the whole package.json-lock file in Source/..bounded context../Web and rerun "npm install" in the same place
- run "npm start"

## <a name="backend">Backend</a>
- running it
- developing on it
- links to doLittle and other guidelines
- mongoDB 
- how backends are connected / communicate


---
From old "how to contribute" page:


### Running the code for a bounded context 
Each bounded context has its own subfolder in the [Source](https://github.com/IFRCGo/cbs/tree/master/Source) folder, containing a .sln file. The folder name per bounded context can be found in the table above.

Everything you need to build and run the bounded context can be found within the specified folder for said bounded context. For example, everything you need to build and run the "Reporting" bounded context, can be found in the [VolunteerReporting](https://github.com/IFRCGo/cbs/tree/master/Source/VolunteerReporting) folder under Source. 

For simplicity, we have also added a generalized guide for running a bounded context below. This step-by-step guide applies to all bounded contexts *except Analytics*.   

In all steps below, replace `{Bounded Context Folder}` with the folder of the bounded context you would like to run.

**Step 1: Run MongoDB in a Docker container**
> docker run -p 27017:27017 mongo

**Step 2: Build and run the .NET Core backend on your local machine**

*(Active path: `cbs\Source\{Bounded Context Folder}`)*

Download nuget dependencies
> `dotnet restore`

Build
> `dotnet build`   

*(Active path: `cbs\Source\{Bounded Context Folder}\Core`)*  

Run locally
> `dotnet run`

Open browser at address http://localhost:5000/swagger to access Swagger.

**Step 3: Building and running the Node.js/Angular.js frontend on your local machine**

*(Active path: `cbs/Source/{Bounded Context Folder}/Web`)*

Restore dependencies
> `npm install`

Build and host locally
> `npm start`

Open http://localhost:4200/ in your browser to access the UI.

**Step 4: (Optional) Populating the database with test data**

To populate the database with test data, go to http://localhost:5000/swagger and use the TestDataGenerator API. This will retrieve test data from the /Web/TestData folder and add it to the database. 

## Backlog
Each bounded context has its own backlog that can be found on the [GitHub project page](https://github.com/IFRCGo/cbs/projects).  
For example: The backlog for the "Volunteer Reporting" bounded context can be found on the "Volunteer Reporting" [project page](https://github.com/IFRCGo/cbs/projects/4). 

Any issue labeled ["good first issue"](https://github.com/IFRCGo/cbs/labels/good%20first%20issue) will also have a label referencing the bounded context it belongs to so that you will be able to find the source code for the bounded context as explained above. 

## Next steps
1. Find an issue you want to work on. Issues labeled ["good first issues"](https://github.com/IFRCGo/cbs/labels/good%20first%20issue) are issues that should be relatively easy to get started on without too much background information. 
1. Create a fork. In order to contribute to this project, you will need to [fork](https://help.github.com/articles/fork-a-repo/) this repository.
1. Create a [branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), make changes and test them. All commits must be related to an [issue](./issues.md) by adding a #{number of issue} to the comment.
1. Synchronize your fork. Keep your fork synchronized with the CBS repository to avoid conflicts, as described [here](https://help.github.com/articles/syncing-a-fork/).
1. Create a pull request. Once your changes are ready, create a [pull request](https://help.github.com/articles/creating-a-pull-request/) and reference the issues you have worked on.
