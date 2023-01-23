## Getting started

You can install nexport with pip using the following Terminal/Command Prompt command:

```shell
$ pip install nexport
```

Since nexport's submodule functions have been elevated, you can simply import it with the following line in your Python environment:

```python3
import nexport
```

## Export functions

## Import functions

## Utility functions

### `calculate_params()`

This function exists to provide a way to calculate the number of trainable parameters that exist in an instantiated model.

<table>
  <tr>
    <th colspan=2>Current Support</th>
  </tr>
  <tr>
    <td>PyTorch</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Keras/TensorFlow</td>
    <td>No</td>
  </tr>
</table>

#### Usage

```python3
params = nexport.calculate_params(model=model,
                                  param_type="wb",
                                  architecture="linear"
)
```

#### Arguments

| Argument     | Data type | Default | Description                                 |
| :----------: | :-------: | :-----: | :------------------------------------------ |
| `model`      | object    |         | Instantiated PyTorch model                  |
| `param_type` | string    | `t`     | Types of parameters to be returned in count |

> Accepted values for `param_type`: `['w', 'b', 't', 'wb', 'wt', 'bt', 'wbt']`

#### Output

| Output   | Data type | Description                                                             |
| :------: | :-------: | :---------------------------------------------------------------------- |
| `params` | list      | List of parameter counts sorted by order of `param_type` argument value |