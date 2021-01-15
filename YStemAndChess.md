# Y STEM and Chess

## Built with Angular 9

This is the primary front-end component of the application. We built it using Angular 9. If you are not familiar with Angular here is a good resources to get started learning the fundamentals ([Angular](https://angular.io/guide/architecture)) Let's go through the layout.

# Layout

Most of the code any of us will have to modify or worry about will be contained within the "src/app" folder from the root of YStemAndChess. Although, there are important aspects to know within the source folder. 

## Environment Variables

All of our environment variables for this component are stored in the "environments" folder. Within this folder there should be two environment files, `environment.ts` and `environment.prod.ts`. For development any new environment variables should be added to the `environment.ts` file. 

## Assests

All of our images on the site are stored in the `assests` folder within the `src` folder. Within this folder there is a directory for every page on the site with images. If you plan to add new images to the site, please add them to the assets folder into the corresponding page directory.

## App

Most of the functional code you will see on the site is contained within the `app` folder. Here we will find a few directories, `header`, `pages`,`footer`, and `_modal`. Let's go through the purpose of each.

### _Modal

This is a simple angular module that creates a loading screen on the page when called. Currently it is only used when players are finding game on our servers.

### Header

Within this directory is the code for the header of the site carried across every page. Any code that has to do with the header is stored here, and it is not just styling. Here we have logic for finding a game, leaving a meeting, determining user permissions, and logging out.

### Footer

Within this directory is the footer for the site used across every page. The code in this component is fairly simple with only HTML5 and SCSS.

### Pages

This directory contains the code for all of the pages across the site. Let's go over the important components to know about.

The `play` component is a component used across pages to display the chess board to student/mentor sessions. This component additionally contains the [Agora](https://www.agora.io/en/) module which is used as our video streaming service. We use web sockets to transfer events on the front-end to the our [ChessServer](Add url here) component. Once our chess server has sent a socket message back to our `play` component we post the data to our chess client component. The chess board itself and logic is contained within the [ChessClient](https://github.com/YSTEMandChess/app.ystemandchess.com/wiki/ChessClient) component outside of Angular.

The 'piece-lessons' component is the component used to allow students to choose lessons. Code in this component deals with the stock fish server, and GET requests to our API for the lessons. The child component of this component is `play-lesson`, which will display the chess board to the user.

The other components within the `pages` directory are all different pages across the site. None of them are a child component in any way, unlike the other components I discussed.

# Local Storage

## Cookies

Currently cookies are the only form of browser storage used on the web app. Cookies are used to store user information to keep them logged in for a period of time. That way a user can leave or refresh the page and continue to be signed in. We store users information using a JWT web token that is sent to the server and verified. Any information that needs to be stored about the user across pages should be added to the cookie. Cookies are checked and verified in the header component which is embedded into every page on the site within initialization of the page. Information in the cookie is also used to prevent users from accessing pages they should not. This logic is within the header component as well.

In the future if we need more complex local storage feel free to use other forms of local storage.



