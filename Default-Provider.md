
# [Back to Menu](PyConFigue)
# Default Provider

## I- When to use it

This provider is used to define default values for soae keys of your configuration.

## II- How to use it

To use it define your default configuration as a class and use it to construct the DefaultProvider.

```python
from pyconfigue.providers import DefaultProvider

class DefaultConFigue(MyConFigueModel):
    CONFIG_KEY = "test_value"
    CONFIG_KEY_2= 2
    CONFIG_KEY_3 = ["1", "2"]
    CONFIG_KEY_4 = MyPydanticModel(key1={"k1": "1", "k2": "2"}, key2=1.2)

default_provider = DefaultProvider(DefaultConFigue())
```

## III- Options

This provider support multiple default configurations as a dict as long as a configue_selector is defined.

The example below show how to do it:

```
class DevConFigue(MyConFigueModel):
    CONFIG_KEY = "value"
    CONFIG_KEY_2= 2
    CONFIG_KEY_3 = ["1", "2"]
    CONFIG_KEY_4 = MyPydanticModel(key1={"k1": "1", "k2": "2"}, key2=1.2)

class ProdConFigue(MyConFigueModel):
    CONFIG_KEY = "value_prod"

configs={
    "DEV":"DevConFigue",
    "PROD":"ProdConFigue",
}

def configue_selector(configues: dict[str, Any]) -> Any:
    """Select the ConFigue object based on env variable"""
    return configues.get(environ.get("ENV", "DEV"))

default_provider = DefaultProvider(configs,configue_selector)
```
