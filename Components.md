**FireJSX exports the following components for faster and easy to make webpages**

+ **Link**: Use to navigate pages (in-project only). Preloads page content `onMouseEnter` event. Treat it as a normal anchor tag.

+ **Head**: Injects children to head element. A wrapper around react-helmet. Allows SSR.

+ **LazyLoad** Enables lazy loading and SSR of components.

+ **Loader** Show progress bar on page load and Link

### Example

Make a page `coms` in your pages dir.

*coms.jsx*

```jsx
import Wrap from "firejsx/Wrap";
import {hot} from "firejsx/Hot";
import Head from "firejsx/Head";
import Loader from "firejsx/Loader";
import Link from "firejsx/Link";

Wrap(() => {
    return (
        <div>
            <Head>
                <title>Index Page</title>
            </Head>
            <Loader effect={React.useEffect} delay={2000}>
                <span style={{color:"blue"}}>Loading text with 2s delay</span>
                {/*use Loader on page root, delay is optional*/}
            </Loader>
            <br/><br/>
            <Link href="/index">Link to Index Page</Link>
        </div>
    )
},hot)
```
In the above example, we've implemented `Head`, `Loader`, and `Link` components.

> Note that page links always start with a '/'

## LazyLoad

Let's create a component `lazy` as `lazy.jsx` in the `src/components` dir.

*src/components/lazy.jsx*
```jsx
export default function () {
    return (
        <div style={{backgroundColor:"yellow"}}>
            I am a lazy component
        </div>
    )
}
```
You can lazy-load this component using `LazyLoad(()=>import("../components/lazy"))`

Let's edit the `coms` page to include it in lazy fashion.

*src/pages/coms.jsx*
```jsx
import Wrap from "firejsx/Wrap";
import {hot} from "firejsx/Hot";
import Head from "firejsx/Head";
import Loader from "firejsx/Loader";
import Link from "firejsx/Link";
import LazyLoad from "firejsx/LazyLoad"; //import LazyLoad

Wrap(() => {
    const Lazy = LazyLoad(()=>import("../components/lazy")); //LazyLoad

    return (
        <div>
            <Head>
                <title>Index Page</title>
            </Head>
            <Loader effect={React.useEffect} delay={2000}>
                <span style={{color:"blue"}}>Loading text with 2s delay</span>
                {/*use Loader on page root, delay is optional*/}
            </Loader>
            <br/><br/>
            <Link href="/index">Link to Index Page</Link>
            <Lazy/> {/*Use it is a regular component*/}
        </div>
    )
},hot)

```
