# About Sitecore Bootcamp

Sitecore Bootcamp is a project which is designed to simplify deployment of Sitecore solutions and to make artifact as simple as possible. 

### Why

There is no both universal, simple, easy-to-upgrade and easy-to-use approach of deploying Sitecore application. Bootcamp tries to create this way, so let me tell you how.

### How

Imagine you have simple Sitecore site with a couple of .cshtml files and a few config files. Lets assume that you want to deploy this solution to Azure Web Apps, for example. 

With Sitecore Bootcamp, this is very simple:
**1.** Open NuGet Console and type:
```ps
Install-Package Sitecore.Bootcamp
Install-Package Sitecore.NoSql
Install-Package SC-AsFiles -Version 8.1.0.151207
```
**2.** Publish site via Visual Studio Publishing  
**3.** Open `mysitecoresite.azurewebsites.net` and wait a couple of minutes while it is installed  
**4.** Open `mysitecoresite.azurewebsites.net/sitecore`, log in to Content Editor and create necessary items for .cshtml files  
**5.** Perform publish and enjoy working website

Note, that in the solution there are **no Sitecore out-of-the-box files** excepting for assemblies placed in App_Bin folder (as links, so you don't need to include them to the version control system). In addition, these assemblies are not added as references so it does not slow down Visual Studio.

### What happens under the hood?

Sitecore.Bootcamp consists of `Default.aspx` file and `Sitecore.Bootcamp.dll` assembly. After deployment, Sitecore assemblies are not loaded into application pool because they are stored in a different folder, and there are no Sitecore web.config file so no run time error shown.

During first request, Default.aspx file runs code in `Sitecore.Bootcamp.dll` assembly which:
* detects current Sitecore version using `App_Bin/Sitecore.Kernel.dll`
* downloads default static files (including configuration files) from `dl.sitecore.net` cloud service
* default Sitecore web.config is placed in the root which will cause application pool recycle by the end of the request
* assemblies from App_Bin folder are moved to bin folder
* request ends and application pool restarts, having all necessary Sitecore files to run

**Note**, in this example Sitecore.NoSQL project is used which removes need Sitecore in SQL databases; but in fact it is not necessary - instead of using NoSQL you can add ConnectionStrings.config file and update connection strings.