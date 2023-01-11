## Summary

<!-- Ugly HTML table -->
<table>
  <tr>
    <td rowspan=2><a href="https://github/com/JordanWelsman/nexport">nexport</td>
    <td colspan=4>PyTorch</td>
    <td colspan=4>Keras/TensorFlow</td>
  </tr>
  <tr>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#text-document-txt">.txt</a></th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#javascript-object-notation-file-json">.json</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#comma-separated-value-file-csv">.csv</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#extensible-markup-language-file-xml">.xml</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#text-document-txt">.txt</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#javascript-object-notation-file-json">.json</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#comma-separated-value-file-csv">.csv</th>
    <th><a href="https://github.com/JordanWelsman/nexport/wiki/Supported-File-Formats#extensible-markup-language-file-xml">.xml</th>
  </tr>
  <tr>
    <td>Currently supported</td>
    <td>Yes</td>
    <td>Yes</td>
    <td>No</td>
    <td>No</td>
    <td>WIP</td>
    <td>No</td>
    <td>No</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Planned support version</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History#010-10272022">0.1.0</a></td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History#020-12232022">0.2.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History">0.6.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History">0.7.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History#040-tbc">0.4.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History">0.5.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History">0.6.0</td>
    <td><a href="https://github.com/JordanWelsman/nexport/wiki/Version-History">0.7.0</td>
  </tr>
</table>

## Example network

This is the network used to show examples of each file structure. It was generated using [NN SVG](https://alexlenail.me/NN-SVG/), a tool written by [Alex Lenail](https://alexlenail.me/).

<details>
  <summary>View example network</summary>

<img src="https://user-images.githubusercontent.com/61209125/211701500-bb9d618a-7392-4b61-8c3e-6a9c93091be5.png" width=500>

</details>

## Text document (`.txt`)

The text document was the first format to be supported by nexport (since as it was simply just a dump of the model's parameters. However, the format 

### Example file

<details>
  <summary>View example</summary>

```text
[[-0.7, 0.6]
 [-0.1, -0.4]
 [0.5, -0.8]]

[-0.1, 0.8, -0.2]


[[-0.9, 0.2, 0.8]]

[0.3]
```

</details>

## JavaScript Object Notation file (`.json`)

JSON was chosen as the next file format to receive support due to its human-readability. This also drove the switch from `.txt` in [inference-engine](https://github.com/BerkeleyLab/inference-engine) as the network structure is more apparent at first glance.

### Example file

<details>
  <summary>View example</summary>

```json
{
  "hidden_layers": [
    [
      {
        "weights": [
          -0.7,
          0.6
        ],
        "bias": -0.1
      },
      {
        "weights": [
          -0.1,
          -0.4
        ],
        "bias": 0.8
      },
      {
        "weights": [
          0.5,
          -0.8
        ],
        "bias": -0.2
      }
    ]
  ],
  "output_layer": [
    {
      "weights": [
        -0.9,
        0.2,
        0.8
      ],
      "bias": 0.3
    }
  ]
}
```

</details>

## Comma-Separated Value file (`.csv`)

### Example file

<details>
  <summary>View example</summary>

> File structure does not yet exist.

</details>


## Extensible Markup Language file (`.xml`)

### Example file

<details>
  <summary>View example</summary>

> File structure does not yet exist.

</details>