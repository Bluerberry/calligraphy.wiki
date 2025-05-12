**Calligraphy** is a Python library for flexible function overloading, input validation, and auto-generated documentation — ideal for command-based systems like Discord bots.

The primary focus of Calligraphy is to be **powerful**. It shines in high-level, low-traffic logic where developer control and clarity matter most.

## Usage

Calligraphy lets you define structured input signatures for functions, enabling:

- **Validation** — Type checking, casting, and constraints.
- **Overloading** — Dispatch based on input shape.
- **Inline documentation** — For auto-generated docs/help

### Example

```python
@calligraphy('(int) count [--verbose]')
def repeatAction(*args, **kwargs):
    ...
```

When this command is called with a string like `"5 --verbose"`, Calligraphy parses and validates the input, and dispatches to the function with:

```python
count=5, verbose=True
```
