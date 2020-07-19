# LTW'S developer dairy
## 19/07/2020
* Deploy to GitHub Pages: A simple way to deploy your Angular app is to use GitHub Pages.

The first step is to create a GitHub account, and then create a repository for your project. Make a note of the user name and project name in GitHub.

Then all you need to do is run ng build --prod --output-path docs --base-href PROJECT_NAME, where PROJECT_NAME is the name of your project in GitHub. Make a copy of docs/index.html and name it docs/404.html.

Commit your changes and push. On the GitHub project page, configure it to github page following steps [here](https://docs.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch).

And that's all you need to do! Now you can see your page at https://USER_NAME.github.io/PROJECT_NAME/.

You can also use angular-cli-ghpages, a full featured package that does this all this for you and has extra functionality. All you need is a single command:

ngh --dir=dist/docs
It takes care of pushing to the gh-pages branch and copying your index.html to 404.html.

* Use a github action, follow steps [here](https://github.com/marketplace/actions/angular-deploy-gh-pages-actions)


## 18/07/2020
* Testing DevExtreme demo for Angular [here](https://github.com/DevExpress/devextreme-angular-template/blob/master/README.md)
* Step by step [here](https://js.devexpress.com/Documentation/Guide/Angular_Components/Getting_Started/Create_a_DevExtreme_Application/)
* Add app `npx devextreme-cli new angular-app app-name`
* Apply an existing theme in `src\themes\metadata.base.json or src\themes\metadata.additional.json`
```
{
    // ...
    "baseTheme": "material.blue.light",
    // ...
}
```
* Build the theme `npm run build-themes`
* TODO:Customise the theme
* Run app

## 07 - 11/07/2020
Study Angular basis:
Component,
MVVM
DI
Service,
get/post
router

## 06/07/2020

Study .net core basis:

* DI: Injecting service, config
* Scope: singleton scoped transient
* Configuration: key value pairs loaded from different source, use bind() to bind to class (options)
* Options: IOption/IOptionSnapShot/IOptionMonitor
* Validation: validating options


## 05/07/2020
* Reinstalled PC a few days ago
* Reinstalled VS, VS code, MSSQL (sa/sa1) etc.
* Restored database using EF following steps in ## 29/02/2020
* Resotred Model package as mentioned steps in ## 30/02/2020.
Note: To use github package, add github URL to nuget.config file under AppData/roaming/NuGet/NuGet.Config, format:
```
  <packageSourceCredentials>
    <github>
        <add key="Username" value="liangtianwang" />
        <add key="Password" value="<secret>" />
    </github>
  </packageSourceCredentials>
```

## 30/02/2020
* Installed CWH.Model package to CWH.Service
   * Add github nuget server source using user name and personal token to VS
   * github nuget server url `https://nuget.pkg.github.com/liangtianwang/index.json`
   * Add dependency in CWH.Service project file
 

## 29/02/2020
* `dotnet -h` for .NET Core CLI help
* Created db connection string in json file
* Updated CWH model using EF core Migration 
    * `add-migration InitialCreate -Context _DBContext` to get inital files, all commands see [here](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/powershell)
    * `Update-Database -Context _DBContext` to apply project schema to db
* Publish CWH model to Github package, following steps [here](https://help.github.com/en/packages/publishing-and-managing-packages/publishing-a-package) and [here](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages) and [here](https://help.github.com/en/actions/publishing-packages-with-github-actions/about-packaging-with-github-actions)

## 05/02/2020
* Installed database tables at google cloud
* Use `Scaffold-DbContext "Server=34.87.237.207;Database=CWH;User Id=sqlserver;Password=123456;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Model -force -verbose -DataAnnotations` to update Model from database (reverse engineering)
  * to force override the existing model classes
  * to show details while work is being done
  * to use annotations rather than Fluent API

Resource: [Reverse Engineering](https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding)

## 01/02/2020 - 03/02/2020
* <em>Agile Software Development - Principles, Patterns, and Practices</em> - Reading Section I

## 30/01/2020
* Created a new repo CleanWaterHealth.Model - a dotnet core library for data model - later will be packaged
* Dotnet EF core basics: [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
* Connect to database, added unit test

## 26/01/2020
* Created Google Cloud SQL instance - cwh (u: sqlserver, p:123456)

## 26/01/2020
* Odata basics - [ASP.NET Core OData now Available](https://devblogs.microsoft.com/odata/asp-net-core-odata-now-available/)
* Created Southern book customer services that will use EF Core and Odata

## 23/01/2020
### Swagger basics
* [ASP.NET Core web API help pages with Swagger / OpenAPI](https://docs.microsoft.com/en-us/aspnet/core/tutorials/web-api-help-pages-using-swagger?view=aspnetcore-3.1)

## 22/01/2020
### **HOORAY!!! GKE DEPLOYMENT WORKED!!**
### Steps:
* Use `gcloud auth login` to login to google cloud
* Use `gcloud config set project <project_id>` to set project
* Use `kubectl get nodes --output wide` to get node IP
* Use `kubectl get service <service_id> --output yaml` to get node port for the service
* **Key point:** Use `gcloud compute firewall-rules create test-node-port --allow tcp:[NODE_PORT]` to allow external access to the port
* Access service from `[node_ip]:[node_port]`. Note that at this point [node_ip] is not an static IP. Check resource for further information of setting up static IP

### Resource:
* [Exposing applications using services](https://cloud.google.com/kubernetes-engine/docs/how-to/exposing-apps)
* [Configuring Domain Names with Static IP Addresses](https://cloud.google.com/kubernetes-engine/docs/tutorials/configuring-domain-name-static-ip)
* [Reserving a static external IP address](https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address#reserve_new_static)
* [Using Cloud NAT](https://cloud.google.com/nat/docs/using-nat) - further study required to fully understanding NAT
## 21/01/2020
### GKE deployment
* Reviewed sample github action for GKE provided by google [here](https://github.com/GoogleCloudPlatform/github-actions/tree/master/example-workflows/gke)
* Followed instruction above, created GKE deployment.yml, service.yml and kustomization.yml. The Github action now run without error. However still cannot get access to the Pod for the deployed containered on GKE
* Reviewed MongoDB commands
* Updated MongoDB Altas IP whitelist to include my refreshed IP on my local machine
* Pulled and deployed docker image in locally container and it worked
## 19/01/2020
### Docker basics - build and run

* Use `docker build` to build docker image
```
docker build -t southernbookservice.
```
* Use `docker create` to create image container
```
docker create southernbookservice
```
* Use `docker start` and `docker run` to start/stop container
```
docker run -it --rm -p 5000:80 --name southernbookservicecontainer southernbookservice
```
* Use ` docker logs <container_id> ` to check logs

**Resources:**
* [Docker images for ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-3.1)
* [ Containerize a .NET Core app](https://docs.microsoft.com/en-us/dotnet/core/docker/build-container)
* [ASP.NET Core Runtime docker image description](https://hub.docker.com/_/microsoft-dotnet-core-aspnet/)

**Developer's notes:**
* bin/object folders must be cleared from the solution because obj\project.assests.json may contain libraries based on local folder directories
* dotnet core docker image includes only asp.net runtime, it does not need a web server as the asp.net runtime will host the .net core app. By contrast, asp.net docker image includes IIS
* Use `FROM mcr.microsoft.com/dotnet/core/aspnet:3.1` for app image

## 18/01/2020
### Docker basics - login and pull

* Use `docker login` to connect to Google Container Registry (under Linux mode):
```
docker login -u _json_key --password-stdin https://gcr.io < keyfile.json
```
keyfile.json being google service account key (.json format)

* Use `docker pull` to get image from Google Container Registry 

* Use `docker save` to save images to local file:
```
docker save <Image:Tag> > C:\1.tar
```
* Use `docker rm` to remove an image. To remove all images, use:
```
@echo off
FOR /f "tokens=*" %%i IN ('docker ps -aq') DO docker rm %%i
FOR /f "tokens=*" %%i IN ('docker images --format "{{.ID}}"') DO docker rmi %%i
```

## 17/01/2020
### Google Could & Github Action basics:
1. Generate a key from GKE service account, get a json key file
2. Encode the whole json string to base64
3. Setup GKE_KEY to the encoded code in GitHub Secret

## 16/01/2020
### Project kick start
1. Created initial solution
2. Pushed to GitHub
3. Created database instance using MongoDB Atlas (Database server)
4. Scope to use Docker for CI
5. Scope to use GitHub Actions for pipeline
6. Scope to use Google Cloud to hold docker and containerize the application



