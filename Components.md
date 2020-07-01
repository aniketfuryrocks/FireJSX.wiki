**FireJSX exports the following components for faster and easy to make webpages**

+ **Link**: Used for navigating pages (in-project only). Preloads page content `onMouseEnter` event.

+ **Head**: Injects children to head element. A wrapper around react-helmet. Allows SSR.

+ **LazyLoad** Enables lazy loading and SSR of components.

**Example**

```jsx
import Link from "firejsx/Link"
import Head from "firejsx/Head";
import LazyLoad from "firejsx/LazyLoad.js";

export default () => {
    const Markdown = LazyLoad(()=> import("markdown-to-jsx"));
    return (
        <div>
            <Head>
                <title>Index Page</title>
            </Head>
            <Link to="/about">Link to About Page</Link>
            <Markdown>
                # This is a lazy loaded component
            </Markdown>
        </div>
    )
}
```