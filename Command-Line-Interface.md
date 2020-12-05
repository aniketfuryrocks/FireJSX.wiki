## Usage

       firejsx <flag>

## Flags


`[-p, --pro]`

      use production chunks. NODE_ENV : production

`[-e, --export]`

      export project for distribution

`[-d, --disk]`

      store chunks to disk instead of memory while in dev server

`[-s, --ssr]`

      Server Side Render. Available only with -d and -e

`[-E, --export-fly]`

      export project for distribution and for fly build

`[-c, --conf]`

      path to FireJS config file

`[--port]`

      port for dev server, default: 5000

`[--addr]`

      address for dev server, default: localhost

`[--disable-gzip]`

      Disable gzip in dev server

`[-V, --verbose]`

      print webpack stats on error

`[-l, --log-mode]`

      Log Mode. silent (log errors only) | plain (Log without styling i.e colors and symbols)

`[--disable-plugins]`

      disable plugins

`[--pages]`

      path to pages dir, default : root/src/pages

`[--out]`

      path to output-dir, default: root/out

`[--dist]`

      path to dir where the build is exported, default: root/out/dist

`[--fly]`

      path to dir where the fly build is exported, default: root/out/fly

`[-h, --help]`

      print help

`[-v, --version]`

      print version

## Example(s)
          
`firejsx -esp`

      export server-side rendered production build

`firejsx -dsp`

      write to disk when using dev server with the server-side rendered production build
