# `nexport.export()`

This function is the meat of nexport. It allows users to pass in a model compiled with either PyTorch or TensorFlow and export it to any supported file type.

## Usage

```python3
import nexport

nexport.export(model=model,
               filetype="json"
               filename="model",
               indent=4,
               verbose=1,
               include_metadata=True,
               model_name="Example Model",
               model_author="Jordan Welsman"
)
```

## Arguments

| Argument           | Data type | Default                | Description                                                    |
| :----------------: | :-------: | :--------------------: | :------------------------------------------------------------- |
| `model`            | object    |                        | Instantiated PyTorch model                                     |
| `filetype`         | string    |                        | Intended export filetype extension                             |
| `filename`         | string    | `model`                | Name to be used for output file                                |
| `indent`           | integer   | `4`                    | Number of spaces to be used to indent JSON object              |
| `verbose`          | integer   | `1`                    | Degree of status output for model export                       |
| `include_metadata` | boolean   | `False`                | Whether to include arguments as metadata header in output file |
| `model_name`       | string    | `My Model`             | Name of model to be used in metadata header                    |
| `model_author`     | string    | Name of logged-in user | Name of author of model to be used in metadata header          |

### Accepted arguments

| Argument           | Required           | Accepted values                                 |
| :----------------: | :----------------: | :---------------------------------------------- |
| `model`            | :white_check_mark: | Any fully-connected PyTorch or TensorFlow model |
| `filetype`         | :white_check_mark: | `txt`, `json`, `csv`, `xml`                     |
| `filename`         | :x:                | Any string                                      |
| `indent`           | :x:                | `0`, `1`, `2`, `3`                              |
| `verbose`          | :x:                | `True`, `False`                                 |
| `include_metadata` | :x:                | `True`, `False`                                 |
| `model_name`       | :x:                | Any string                                      |
| `model_author`     | :x:                | Any string                                      |

## Returns

> This function does not currently return anything, but a success boolean return is planned.

## Side-effects

This function exports the passes model to a file created in the directory nexport is called from. In most cases, this is where the calling file is located. If you are using Jupyter, the file will be created where the notebook is located.