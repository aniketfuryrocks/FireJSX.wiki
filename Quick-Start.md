>  You can find the src for this website [here](https://github.com/eAdded/FireJSX-Examples)

Create a new project with `yarn init` or `npm init`

## Install

install FireJSX using **yarn** or **npm**

**yarn**

```bash
$ yarn add firejsx react react-dom
```

**npm**

```bash
$ npm install firejsx react react-dom
```

## Make A Page

Make dirs `src/pages` in the project root. This dir will contain all the pages required for our brand-new website.

Make a file **index.jsx** in that dir. This file will be the home page of our website.

```jsx
import Wrap from "firejsx/Wrap";
import {hot} from "firejsx/Hot";

Wrap(() => {  
  return (
    <div>
        <h1>My first FireJSX web page</h1>
    </div>  
  )
},hot)
```

Add the following **script(s)** to **package.json**

```json 
"scripts": {
    "dev": "firejsx"
}
```

Now run using **yarn** or **npm**

**yarn**

```bash
$ yarn run dev
```

**npm**

```bash
$ npm run dev
```

Navigate to URL logged into the terminal and there it says `My first FireJSX web page`.

**From now we will use [yarn](https://yarnpkg.com/) as our default package manager**