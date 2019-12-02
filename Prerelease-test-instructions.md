> <img alt="Package" height="70" src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/package.svg" width="70" valign="bottom"> The last step in a Pull Request is to verify that a new **feat**ure or defect **fix** really works. :smile:

## How to create a _local_ Node.js distribution (package) and test it

Artifact repositories like NPM and JFrog ("OneArtifactory") store the Node.js distributions as `*.tgz` "bundles. So whenever you run `npm install cold-blooded-module`, the Node Package Manager sends a request to an artifact registry, which responds by downloading a bundled file (in this case `cold-blooded-module.tgz`).

### npm-pack

`npm pack` lets you do the same thing on your local machine. And, instead of requesting a package using HTTPS, you can request a local package with a physical file path, e.g.:

```shell
npm i /path/to/your/local/npm/pack/distribution.tgz
```

## Step-by-step: how to verify a _local_ Node.js distribution

> <img alt="Terminal" height="50" src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/terminal.svg" width="50" valign="bottom"> **Run the following instructions in a Terminal (command-line interface).**

1.  **Clone the repo**

    ```shell
    git clone https://github.com/commonality/archetypes-quantity.git
    cd archetypes-quantity/
    ```

1.  **Checkout the topic branch you want to test**.

    ```shell
    # Example feature branch
    git checkout 10-feat-extend-object-variable
    ```

1.  "**Build**" the **distribution package**. 

    _Run:_

    ```shell
    npm run bundle
    ```

    _Sample output:_

    The last line will output the **absolute path to the package**, e.g.:

    ```shell
    Package location:

    /path/to/local/repo/archetypes-quantity/archetypes-quantity-1.1.0.tgz
    ```

    ---

    <details><summary><em>Click/tap to view full <code>npm pack</code> output...</em></summary><blockquote><p>

    ```shell
    npm notice 
    npm notice 📦  @archetypes/quantity@1.0.0
    npm notice === Tarball Contents === 
    npm notice 1.4kB   LICENSE                         
    npm notice 21.7kB  dist/@archetypes/quantity.esm.js
    npm notice 34.9kB  dist/@archetypes/quantity.js    
    npm notice 739.7kB npm-shrinkwrap.json             
    npm notice 8.1kB   package.json                    
    npm notice 18.8kB  README.md                       
    npm notice === Tarball Details === 
    npm notice name:          @archetypes/quantity                    
    npm notice version:       1.0.0                                   
    npm notice filename:      archetypes-quantity-1.0.0.tgz           
    npm notice package size:  184.0 kB                                
    npm notice unpacked size: 824.5 kB                                
    npm notice shasum:        c743d5f8ef2d2e7790283ca4c48f516d4d687fec
    npm notice integrity:     sha512-1LISGVzU1ODki[...]deiUKukOsFSLQ==
    npm notice total files:   6                                       
    npm notice 
    archetypes-quantity-1.0.0.tgz
    ```

    </p></blockquote></details>

    ---


1.  **Copy** the full path to the packaged module

    ```shell
    # This works on MacOS (bash); dunno about PowerShell
    echo "$(pwd)/$(ls *.tgz)" | pbcopy
    ```

1.  **Create another directory** somewhere else on your hard-drive:

    ```shell
    mkdir -p /path/to/temp/test/directory/ && cd $_
    ```

1.  **Initialize with npm** (the <kbd>--yes</kbd> argument accepts all defaults):

    ```shell
    npm init --yes
    ```

1.  **Install your local package** with npm

    ```shell
    npm i /path/to/local/repo/archetypes-quantity/archetypes-quantity-1.1.0.tgz
    ```

1.  **Start a Node.js REPL**

    ```shell
    node
    ```

1. Import/`require` the **archetypes-quantity** module

    ```shell
    const quantity = require('@archetypes/quantity')
    
    # OR

    import quantity from '@archetypes/quantity'
    ```

1. Try stuff out!

<!-- Do not remove this line or anything under it. -->

[octicon-link-external]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/link-external.svg
[octicon-terminal]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/terminal.svg
