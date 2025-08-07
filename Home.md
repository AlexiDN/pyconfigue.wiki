# PyConFigue

## Presentation

PyConFigue aims to simplify configuration for large python applications with multiple configuration sources.

The key features are:

- Multiple configuration sources support using configuration providers
- Sources priority managment using a layer based model
- Typed configuration
- Autocomplete from IDEs
- Support of objects configurations using [Pydantic](https://docs.pydantic.dev/latest/)

## ConFigueModel

The ConFigueModel is the model of your configuration. 
Why do you need a configuration model? Because everybody hates configurations with magic keys.
Here you define all the keys and types associated into a model.

To define your ConFigue Model you just have to do the following.

```python
from pyconfigue import ConFigueModel
from pydantic import BaseModel

class MyPydanticModel(BaseModel):
    key1: dict[str, str]
    key2: float

class MyConFigueModel(ConFigueModel):
    CONFIG_KEY: str
    CONFIG_KEY_2: int
    CONFIG_KEY_3: list[str]
    CONFIG_KEY_4: MyPydanticModel
```
> **Note that all your keys need to be defined in uppercase**

## ConFigueValidationModel

Some of your configuration values may be complex objects.<br>
For this purpose you should use [Pydantic](https://docs.pydantic.dev/latest/) models to define your complex objects. After doing so you will need a ConFigueValidationModel to validate your model to providers.

Do it like so:

```python
from pyconfigue import ConFigueValidationModel

class MyConFigueModelValidator(ConFigueValidationModel,MyConFigueModel):
    """Pydantic Model validator for your configue"""
```

## ConFigueManager

The ConFigueManager is the entrypoint of your config. By inheriting from your ConFigueModel and ConFigueManager it uses providers

Define Your ConFigueManager like that:

```python
from pyconfigue import ConFigueManager
class MyAppConFigueManager(ConFigueManager, MyConFigueModel):
    pass

CONFIG=MyAppConFigueManager(my_providers)
```

Then you can use your configuration like that:

```python
from .app_config import CONFIG

print("CONFIG VALUE of CONFIG_KEY",CONFIG.CONFIG_KEY)
```

## Providers

Providers are the heart of your ConFigue. The goal of a provider is to return the value associated to a ConFigue key.<br>

**There is 2 main classes of Providers:**

The StaticConFigueProvider is a Provider that load all the key/value pairs at startup and can't change during the execution of the program.<br>
The DynamicConFigueProvider on the other side get the value associated to a key during execution so it can handle configuration modifications without restarting the program.

### 1 - [DefaultProvider](default_provider)

### 2 - [EnvProvider](env_provider)

### 3- File Providers

- [StaticFileProvider](static_file_provider)

- [DynamicFileProvider](dynamic_file_provider)

### 4- Database Providers

***Comming Soon***

