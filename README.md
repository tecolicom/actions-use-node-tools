# actions-use-node-tools

This GitHub action installs Node.js global packages and caches them
for later use.  When executed next time with same package list, and
any other environment are not changed, installed files are extracted
from the cached archive.

When valid cached archive is not found, all packages are installed by
`npm install -g` command.

Output is same as [`@actions/cache`](https://github.com/actions/cache).

## Usage

```yaml
# inputs:
#   tools:   { required: true,  type: string }
#   cache:   { required: false, type: string, default: yes }
#   key:     { required: false, type: string }
#   verbose: { required: false, type: boolean, default: false }

- uses: tecolicom/actions-use-node-tools@v1
  with:

    # npm packages to install globally
    tools: ''

    # Cache strategy
    #
    # yes:      activate cache
    # no:       no cache
    # workflow: effective within same workflow (mainly for test)
    #
    cache: yes

    # Additional cache key
    key: ''

    # Verbose output
    verbose: false
```

## Example

```yaml
- uses: tecolicom/actions-use-node-tools@v1
  with:
    tools: netlify-cli
```

Multiple tools:

```yaml
- uses: tecolicom/actions-use-node-tools@v1
  with:
    tools: netlify-cli vercel
```

## See Also

### [tecolicom/actions](https://github.com/tecolicom/actions)
