# Create React App
- Make sure that node version 20 is used, `nvm use 20` and `node -v` should be 20.x.x .
- `npm create vite@latest . -- --template react` and choose the correct settings, the location of the project is '.' since the repository was already created.
- For local development, create `.env.local` file and define `VITE_API_BASE` where its value is the localhost of the running API project.
- install required packages, by running 
```
 npm add axios react-router-dom
 npm add -D eslint @types/node
```
- Push the created Project.
