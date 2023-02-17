This section is just to describe the program flow in the web application as a reminder for building new features. 
A quick rundown of the moving parts in the web application for reference. 

## Structure
The current structure is made up of:
* a Service
* a Page Model, the html.cs file
* a Page, the html file

A Service needs to have an interface for testing and injection purposes, and needs to be registered with the app builder in program.cs. The Service is responsible for accessing the API. To do so it needs an HttpClient, which is also injected and registered as a requirement in program.cs:

![image](https://user-images.githubusercontent.com/1981302/219515307-27edfa09-d8c6-42df-855f-0353cdf953d4.png)

This Service now has an httpClient with a base url as above. Within the Service we can then call specific parts of the api, on top of that base url:

![image](https://user-images.githubusercontent.com/1981302/219515495-7e4e3cf1-3b09-4feb-9492-c6bdb0b29bc9.png)

Once the Service is set up and accessing the API, the Page Model can have the Service injected. The Page Model can then get information from the Service, and have it a property which is accessible in the Page using @Model.PropertyName. 