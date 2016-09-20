## How to publish to IIS
Here is the steps, assuming you are using windows client, windows 7, 10 or… and not a windows server:

***

1. Open IIS and add an application under the Default Web Site.
2. Make sure the Application pool assigned to the application is using .net version 4.
3. Configure the application on your IIS to use windows authentication.
4. Create databases required for the application to run on your SQL server (or SQL server express)
5. Change the web.config file to point to the new databases.
6. Publish the web application to your IIS.
7. Open up your firewall to allow incoming traffic to port 80 (or 443 in case of SSL)
8. Open up internet browser and browse to the application (http://[your ip]/[application name] )

There are very many good documents explaining in details how to publish your asp.net web application into iis. Here are some: <br/>
http://www.asp.net/mvc/overview/deployment/visual-studio-web-deployment/deploying-to-iis <br/>
https://docs.asp.net/en/latest/publishing/iis.html <br/>
https://docs.asp.net/en/latest/publishing/iis-with-msdeploy.html <br/>
