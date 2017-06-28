1. Create a `webapi` website in IIS
    1. Point the website to the `WebAPI.API` project folder 
    1. Add `webapi` to the host name field to filter all `webapi` requests to the new website
    1. Modify your `hosts` file to map `127.0.0.1` to `webapi`
    1. Update the web api application pool to enable 32 bit applications
1. Create a `dashboard` website in IIS
    1. Point the website to the `WebAPI.Dashboard` project folder
    1. Add `dashboard` to the host name field to filter all requests to the new website
    1. Modify your `hosts` file to map `127.0.0.1` to `dashboard`
1. Download a [ravendb](https://ravendb.net/downloads) zip file. 
     1. Extract the `Web` folder 
     1. Create a `ravendb` website in IIS
     1. Point the website to the `Web` folder
     1. Set the port to `8080`