Follow these **2 simple steps** to get your first FireJSX site spinning.

## Install

install using **yarn** or **npm**

**yarn**

```bash
$ yarn add firejsx react react-dom
```

**npm**

```bash
$ npm install firejsx react react-dom
```

## Make A Page

Make dirs `src/pages` in the project root. This dir will contain all the pages required for our brand-new hello world website.

Make a file **index.jsx** in the dir. This file will be the home page of our website.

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