# Welcome to Robot Coding Wiki!

## Q: How do I Setup an instance locally?

In order to run the application we need to install the following:
* Node.js(https://nodejs.org/en/download/)
* Sass(https://sass-lang.com/install)

And after installing the requirements.

run ```npm install``` inside the directory

## Q: How do I start the application?

### You can start the application by using this command:
* yarn start(if you already installed yarn on your machine)
* npm run start

## Q: How to run a test?

* npm run test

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
      -components
    -utils
    index.tsx
```

**appRoot** - a location where your parent App is located and the routes.

``` -routes ``` where you will place the routes of your components which has public routes and private routes for authentication

**assets** - more concerned on css, images, media(video, sounds, images etc.) a subset of resources.

**components** - more concerned on globally reusable components.

**constant** - storage of statics functions or values.

**containers** - storage of your page features

  ``` -containerName - a container in which being imported in routes to be used in the app. ```

   ```  -components - a subset of components that are being used for a specific container. ```

***utils*** - This is the place to put files that get copied and pasted between many different projects. Things like vanilla JavaScript functions and classes, higher-order components, and other utilities.

## STANDARDS 

- [MaintainableCSS](https://maintainablecss.com/)

- [Reasonable System for CSS Stylesheet Structure.](https://rscss.io/)

- [RULES OF REACT HOOKS](https://reactjs.org/docs/hooks-rules.html)

- [CRUV](http://jamesknelson.com/cruv-react-project-structure/)

