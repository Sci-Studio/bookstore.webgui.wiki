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
> * This will create in repository .github/workflows where a yml file contains build actions, and CI/CD action will be created
> * In GitHub repository -> Settings -> Secrets and Variables -> Actions, you will find Azure 