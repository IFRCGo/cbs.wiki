It is possible to download, build and run the entire CBS system under Docker. This can be done on Windows, Mac and Linux.
In order to work, make sure you have installed the required dependencies

## Install dependencies



### git
windows:
https://git-scm.com/downloads

linux (ubuntu):
`sudo apt install git`

mac: 
?

### nodejs
windows: 
https://nodejs.org/

linux:

`sudo apt install nodejs`

mac: 
?

### npm
windows/linux/mac(?):

`npm install npm@latest -g`

### docker
windows:
https://www.docker.com/get-started

linux (ubuntu):
`sudo apt install docker.io`
`sudo apt install docker-compose`



### .net core 2.2 SDK
https://dotnet.microsoft.com/download/dotnet-core/2.2


## Clone the CBS repository

`git clone https://github.com/IFRCGo/cbs`


## Run docker compose
From the `cbs/Deploy/Compose/` folder, run:

Windows:

`all-build.cmd`

`all-up.cmd` 

Linux/Mac:

`./all-build.sh`

`./all-up.sh`


Note: all-up will build if build has not yet been done. The build can take 10 minutes or more. 

Note II: If you make changes to code, you need to re-run all-build followed by all-up  for the code to be reflected in the runtime environment.

The solution should now be available at http://localhost:8080

You can see the docker containers by running 

`docker ps`

## Shutting down cbs
The docker containers will run until they are stopped.


Windows:

`all-down.cmd`

Linux/Mac:

`all-down.sh`

---


## Exploring CBS
- Try "sending" an SMS using the [Case Report](https://github.com/IFRCGo/cbs/wiki/Glossary---Ubiquitous-language#casereport) format by going to http://localhost:8080/notifications/

- This SMS should then appear on the Case Reports page at http://localhost:8080/reporting/case-report/list/all


---

## Next steps
- Learn more about CBS on the [project website](https://cbsrc.org/)
- [Set up your development environment]
- Learn more about [UI development]
- Learn more about [Backend development]
- Learn more about the [Bounded contexts] in the system
- Dive into the [doLittle architectural framework] in use
- Look at the open [github issues](https://github.com/IFRCGo/cbs/issues)
