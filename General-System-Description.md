# System Components
- Frontend: where users interacts (GitHub Repository: https://github.com/clorenzol/ie-bank-frontend )
- Backend: logic behind (GitHub Repository: https://github.com/clorenzol/ie-bank-backend )
- Infrastructure: deployment (GitHub Repository: https://github.com/clorenzol/ie-bank-infrastructure )

# System Architecture design

## Backend
The backend is the logic behind the other components, it ́s responsible for handling requests, processing data, and interacting with the database.

## Frontend
The frontend is responsible for the user interface and interactions. Here, new features will be developed. These will include a home page when entering the url, and be able to create a new field in the Accounts section, where the user will be able to enter the country of their bank account.

## Infrastructure
The infrastructure is used for the Azure deployment. In this part, Application Insights and Azure Monitor will be added, they will be defined in the parameters of dev and UAT and their functionality will be throughout “main.bicep”. Once the deployment is done,these features will be visible in the Azure Portal and the application insights will be available for the banking web app.
      
# Repository Tools Used:
- Python: used for server-side scripting and application logic.
- Flask: web framework for building RESTful API endpoints and handling
HTTP requests and responses.
- Node.js: for server-side rendering, package management using npm, and
running development servers.
- JavaScript: programming language used for client-side scripting and
interactions
- Vue.js: frontend framework for building dynamic and responsive user
interfaces
- .yml file for deploying both development and UAT environments

# IE Bank architecture system
The following diagram is a visual of the global IE Bank architecture system:
<img width="818" alt="image" src="https://github.com/clorenzol/ie-bank-infrastructure/assets/118300849/52da9c27-681e-4f8e-99be-65a43cb49990">

# Release strategy & environments design
## Strategy
A specific GitHub workflow will be set up for each repository (frontend, backend, and infrastructure). Each of them will have a yml file, where all the information like the secrets, configuration details and variables will be defined there.
The development process will take place in Visual Studio Code (VSCode). Whenever a change is made in VSCode, in order to synchronise them with GitHub, it will be necessary to commit them to make sure everything works properly. This action is the main connection between the local code and the Azure environment where the application will run.

## Deploying environments:
- Development: for Azure
- Local: (run on computer locally)
- UAT: (user acceptance testing - used by end-users)
 
# Git Feature Workflow Strategy:
Git Feature Workflow will be used to create the branching protection rules to the workflow of each repository. It is used since it is a collaborative version control strategy that helps the organisation of the development work. It creates feature branches, facilitates code review, ensures code quality, and promotes effective release management. This process keeps the code in good shape and reduces the chances of errors. Moreover, it helps in organising releases and ensures that the final product is stable and dependable.
In conclusion, this is done to have more control over the pull requests.