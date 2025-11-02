## Deploy to Azure
- Go to Azure  Portal (login first)
- Create a resource (Static Web App)
> * Select Azure subscription 1
> * Select Resource Group (currently fenicsWeb)
> * Enter Web App Name (currently bookstore-web)
> * Hosting plan, select Free: For hobby
> * Deployment Details, select GitHub (static web app not feasible to deploy zip file)
> * Select Organization Sci-Studio, repository `bookstore.webgui`, branch `main`
> * The build presets (React detected automatically), App location `.` (location where package.json is stored), API location leave empty since API is running on another web app, output location `dist` since vite is used
> * Deployment configuration select West Europe (preferably same location as API and database)
> * Review and Create 
- Set up Deployment Configuration
> * After creating resource, Azure will create in repository .github/workflows where a yml file contains build actions,https://github.com/Sci-Studio/bookstore.webgui/tree/main/.github/workflows, and CI/CD action will be created https://github.com/Sci-Studio/bookstore.webgui/actions
> * In GitHub repository -> Settings -> Secrets and Variables -> Actions,https://github.com/Sci-Studio/bookstore.webgui/settings/secrets/actions, you will find Azure static web app token (this allows communication of GitHub with Azure for deployment)
> * Add `VITE_API_BASE` to repository secrets and its value should be the URL for the API web app e.g. https://bookstore-api.azurewebsites.net, very important, adding the URL to Azure static web app environment variables will not work since env variables are resolved at build time in static app. so GitHub actions needs to know it. 
> * Add also `VITE_API_BASE` to Azure, go to resource(static web app, bookstore-web), left hand side, Settings -> Environment Variables, Add `VITE_API_BASE` where its value is the URL of API Web App. 

For reference https://www.youtube.com/watch?v=cIStcPXjxKI