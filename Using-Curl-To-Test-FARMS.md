## Intro
We are able to use curl to test the backend of FARMS. This is because the backend is a simple JSON API that uses http requests to transfer data. 

First you need to use the correct URL. Typically this will start with "/v1/...". Once you are using the correct URL, then you need to specify parameters. This is done by using the '?' character. The rest of the URL is a key=value dictionary that is separated by the '&' character.

For example, to add a company:
`curl -X POST "<server address>:<server port>/v1/companies?name=<name>&addressLine=...."`

The above is sending a POST verb to the address. The Rails backend knows what to do with this information and acts accordingly. 

## Testing Components

For those who are testing components that need data to come before, you must manually create your data. For example, if you are developing the versions page, you need to run some form of the following commands:
```
curl -X POST "<server address>:<server port>/v1/companies?name=<name>"
curl -X POST "<server address>:<server port>/v1/companies/1/divisions?name=<name>"
curl -X POST "<server address>:<server port>/v1/companies/1/divisions/1/projects?name=<name>"
```
Now you are able start adding versions by:

`curl -X POST "<server address>:<server port>/v1/companies/1/divisions/1/projects/1/versions?..."`

For now, you can hard code some of these values into your application webpage (like the company, division, and project id) so that you don't have to worry about how/where you get those values. When the components before versions is done, you will be able to interface with the overview. 

This applies not only to versions, but to all of the data pages (companies, divisions, projects, versions, and files). ### 

## Conclusion
Have fun creating data through these requests. Note that the NetworkManager should automatically create the parameters that you have to create manually. See the 1_companies.js file to see an example of how a company is created.
