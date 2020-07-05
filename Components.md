**FireJSX exports the following components for faster and easy to make webpages**

+ **Link**: Use to navigate pages (in-project only). Preloads page content `onMouseEnter` event. Treat it as a normal anchor tag.

+ **Head**: Injects children to head element. A wrapper around react-helmet. Allows SSR.

+ **LazyLoad** Enables lazy loading and SSR of components.

+ **Loader** Show progress bar on page load and Link

**Example**

```jsx
export default () => {
    const Markdown = LazyLoad(()=> import("markdown-to-jsx"));
    return (
        <div>
            <Head>
                <title>Index Page</title>
            </Head>
            <Loader effect={React.useEffect} delay={800}>
                This text will appear before full page load
                //use Loader on page root, delay is optional
            </Loader>
            <br/><br/>
            <Link href="/about">Link to About Page</Link>
            <Markdown>
                # This is a lazy loaded component
            </Markdown>
        </div>
    )
}
```