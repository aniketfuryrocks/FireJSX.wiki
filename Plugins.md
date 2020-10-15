**Plugins** are a way to expand and customize FireJSX. They can be used to fetch and pass data to pages or listen to events or do much more.

## Registering

Plugins can be registered to FireJS using the `firejsx.yml` file.

```yaml
plugins:
  - example-plugin
```
## Config

We prefer plugins to use the `custom` block from `firejsx.yml`

## Type Defination

Read the full type definition [here](/eAdded/FireJSX/blob/master/src/types/Plugin.d.ts) and related [here](/eAdded/FireJSX/blob/master/src/FireJSX.ts)

## Defining

One can write plugins by exporting a function as default, much like writing react functional components.

The function looks something like this in typescript

```ts
import {Actions, Plugin} from "firejsx/types/Plugin";
import {$} from "firejsx/FireJSX";

export default <Plugin>async function (actions:Actions, $:$) {

}
```

## Actions

The actions object provides you with a bunch of hooks

**onBuild**

```ts
onBuild: (page: string, callback: onBuild_Callback) => void,
```

**initWebpack**

```ts
initWebpack: (callback: initWebpack_Callback) => void
```

**postExport**

```ts
postExport: (callback: postExport_Callback) => void
```


**postRender**

```ts
postRender: (page: string, callback: dom_Callback) => void
```

**initServer**

```ts
initServer: (callback: initServer_Callback) => void
```