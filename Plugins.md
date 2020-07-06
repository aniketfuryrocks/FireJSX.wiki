**Plugins** are a way of expanding and customizing the use of FireJS.

## Registering

Plugins can be registered to FireJS using `firejsx.yml` file.

```yaml
plugins:
  - example-plugin
```
## Config

Plugins can access config `firejsx.yml` through `this.config` variable

**This Plugin API is only valid for <=v0.6.1. Docs for new Plugin API for v0.7.0 will be released soon**

## Types

<details><summary><b>PagePlugin</b></summary><br/>
<p>
Using PagePlugin one can do per page actions, like providing paths and content for dynamic pages or editing the webpack config for the page.

**Constructor** requires you to call the `super` function with the name of the respective page.

```typescript
constructor() {
   super(name_of_the_page);
}
```

***

**onBuild** function is triggered before rendering and after webpack compiler finishes the build.

```typescript
async onBuild(actions, info, ...extra)
```

`actions` object proerties :

<details><summary>renderPage</summary><p>

**Type Def**: (path: string, content?: any) => void

The `renderPage` callback is used to provide [path](Pages-and-Paths) and content for the page.

</p></details>

**info** object type def
```
{
    isSSR: boolean,
    isPro: boolean,
    isExported: boolean
}
```

***

**initWebpack** function is triggered before instantiating the webpack compiler. The `webpackConfig` object is used to tweak the Webpack Configuration for the respected page.

```typescript
initWebpack(webpackConfig: WebpackConfig) {}
```

***

**Example**

```typescript
import PagePlugin from "firejsx/plugins/PagePlugin";

export default class hello extends PagePlugin {
    constructor() {
        super("[author]/[article].js");
    }

    async onBuild(actions,info) {
        actions.renderPage("/aniket/firejs", {name:"This is a content"})
    }
    
    initWebpack(webpackConfig) {
       webpack.output.filename = "hello[contentHash].js"
    }
}
```

Here we are building a plugin which renders the path `/aniket/firejsx` for the page `[author]/[article].js` with content `{name:"This is a content"}`. The page `[author]/[article].js` can access this content using `props.content`.

</p>
</details>

<details>
<summary><b>GlobalPlugin</b></summary>
<p>

Using GlobalPlugin one can perform actions in the global scope, like tweaking the express server or editing the webpack config for all the pages.

***

The `server` arg is nothing but an instance of the express server.

```typescript
initServer(server: Express.Application)
```

***

The `webpackConfig` object can be used to tweak the webpack configuration for each and every page.

```typescript
initWebpack(webpackConfig: WebpackConfig)
```

***

***

`postExport` function is fired after export is complete

```typescript
async postExport()
```

***

**Example**

```typescript
import GlobalPlugin from "firejsx/plugins/GlobalPlugin";

export default class extends GlobalPlugin {
    constructor() {
        super();
    }

    initServer(server) {
        server.post("/hello",()=>console.log("The client said hello using POST"));
    }
    
    initWebpack(webpackConfig) {
       webpack.output.filename = "hello[contentHash].js"
    }

    async postExport(){
    }
}
```

</p>
</details>

***

One can write plugins by exporting a class which extends the required Plugin Interface, much like writing react class components by extending `React.Component`.

exporting as default is not mandatory. You can export multiple plugins from the same file by using different names.

## Local Plugins and Plugins as dependencies

You can create plugins within the project or outside it, or just download it as a node_module. Internally FireJS uses the `require()` function from nodejs to load your plugins.

Plugins can be single page javascript files or full-featured node projects. 