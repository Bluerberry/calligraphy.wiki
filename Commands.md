Calligraphy commands are regular Python functions, decorated to handle structured input. Every command requires a signature, and can be further configured with descriptions, constraints, aliases, and local settings.

A decorated command takes a raw input string as its first argument. This input is parsed and validated, then dispatched to the correct overload, along with any other `*args` and `**kwargs` originally passed into the command.

## Properties
### Signature (**required**)

Defines the expected structure and types of input for a command. A signature acts as a blueprint for how the raw input string is parsed and mapped into arguments.

```python
@calligraphy.signature('(int) price (float) discount')
def discountedPrice(*args, **kwargs):
    ...
```

This expects an integer and a float as arguments. Input like `"25 33.3"` would result in:

```python
price = 25, discount = 33.3
```

To understand how to write more complex signatures, see the Signatures page.

### Constraints (**optional**)
Attach custom validation logic to arguments. Each constraint is a function that receives the typed argument and returns `True` if valid. It can also raise a `Calligraphy.ConstraintError` to report specific issues.

```python
def validatePercentage(value):
    if value < 0 or value > 100:
        raise Calligraphy.ValidationError("Must be between 0 and 100")
    return True

@calligraphy.constraints({
    'price': lambda x: x >= 0,
    'discount': validatePercentage
})
```

> **Note** \
> Constraints are applied _after_ typecasting. Values passed to constraints are already typed.

### Descriptions (**optional**)
Provide human-readable documentation for the command and its arguments. Useful for auto-generated help systems.

```python
@calligraphy.descriptions({
    'command': 'Calculates discounted price',
    'arguments': {
        'price': 'Original price',
        'discount': 'Discount percentage (0–100)'
    }
})
```

### Aliases (**optional**)
Allow alternative names for arguments. Aliases must be unique within the context of a command.

```python
@calligraphy.aliases({
    'verbose': ['v'],
    'quiet': ['silent', 'q', 's']
})
```

### Local settings (**optional**)
Provide local settings that override global behaviour. Local settings are formatted the same as global settings. Read more about global settings [here](#global-settings).

```python
@calligraphy.localSettings({
    fallback: Fallback.RAISE,
    infer_types: True
})
```

## Shorthand
Instead of using multiple decorators, all configuration can be provided at once via the `@calligraphy` shorthand.

```python
@calligraphy('(int) whole | (float) fraction', {
    description: 'A command using shorthand',
    fallback: Fallback.RAISE,
    arguments: {
        'whole': {
            description: 'Integer',
            aliases: ['integer', 'natural']
        },
        'fraction': {
            description: 'Non-integer fraction',
            constraint: lambda x: not x.is_integer()
        }
    }
})

def numbers(*args, **kwargs):
    ...
```

> **Note** \
> Decorator order does not matter — As long as a signature is provided, Calligraphy is happy!