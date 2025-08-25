# StaticFileProvider

## I- When to use it

This provider is used to define configuration variables through files. The provider is static meaning it will load all the files listed to create its configuration object then it will use this object to answer every access to a key.

## II- How to use it

To use the provider simply give your file(s) path(s) as input (you can give a list of paths or just a single path).
Note that if you provide multiple files and some keys are defined multiple times across those files the last occurrence of the key will override the other values.
Supported file formats are toml, yaml and json.

```python
from pyconfigue.providers import StaticFileProvider

MY_FILES=[./johndoe.json,./override.toml]

provider = StaticFileProvider( MY_FILES)
```

## III- Options

You can use a configue_selector to select files depending on some external properties (ex: env variables).

```python

configs_files={
    "DEV":"./dev.json",
    "PROD":"./prod.json",
}

def configue_selector(files: dict[str, Any]) -> Any:
    """Select the config file depending on the env"""
    return files.get(environ.get("ENV", "DEV"))

provider = StaticFileProvider( configs_files,configue_selector)
```