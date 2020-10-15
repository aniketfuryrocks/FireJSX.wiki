FireJSX gives you a global object `FireJSX` which can be referenced to using the `window` object as `window.FireJSX` or just `FireJSX`.

## Type Defination

```ts
interface FireJSX{
    version?: string,        // version of FireJSX
    app?: any,               // *
    lib?: string,            // path to where all js bundles are stored
    prefix?: string,         // ** prefix for paths 
    staticPrefix?: string,   // ** prefix for static dir
    map?: {                  // .map.js file
        content: any,        // content for the current pages
        chunks: PageChunks   // list of chunks needed for the current page
    },
    isSSR?: boolean,         // check if u are running on a server or on the browser
    isHydrated?: boolean,    // check if your page was server side rendered
    linkApi?: {              
        lock: boolean,       // *
        getMapUrl: (url: string) => string, // get path to .map.js file for a page 
        loadMap: (url: string) => Element,  // *
        preloadPage: (url: string, callback: () => void) => void, // preload a page
        loadPage: (url: string, pushState?: boolean) => void, // navigate to a page
        preloadChunks: (chunks: string[]) => void, // preload js files
        loadChunks: (chunks: string[]) => void  // load and run js files
    },
    showLoader?: () => void // *
}
```

> `*` internal use

> `**` configurable using firejsx.yml