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

## Returns

> This function does not currently return anything, but a success boolean return is planned.

## Side-effects

This function creates a file in the same directory as nexport is called from. In most cases, this is where the calling file is located. If you are using Jupyter, the file will be created where the notebook is located.