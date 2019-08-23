# Welcome to Robot Coding Wiki!

## Q: How do I Setup an instance locally?

In order to run the application we need to install the following:
* Node.js(https://nodejs.org/en/download/)
* Sass(https://sass-lang.com/install)

## Q: How do I start the application?

### You can start the application by using this command:
* yarn start(if you already installed yarn on your machine)
* npm run start

## Q: How to run a test?

* npm run test
* yarn start

## Folder Structure
``` 
  -src
    -appRoot
      -routes
        -public.routes
        -private.routes
    -assets
      -css
      -images
      -sounds
      -icons
    -components
      -globallyReusableComponent
    -constant
    -containers
    -utils
    index.tsx
```

**appRoot**

``` -routes ``` where you will place the routes of your components which has a public routes and private routes for authentication

