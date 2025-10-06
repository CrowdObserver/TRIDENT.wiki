# Preparing the data

**TRIDENT** expects two separate `.csv` files as input:

1. **data.csv** — Contains the actual data points.
2. **labels.csv** — Contains the label for each data point.

### `data.csv` format

This file should have three columns, each representing an embedding (coordinate) for every point in your dataset. For example:
<table align="center">

<thead>
    <tr>
        <th align="center">embedding_1</th>
        <th align="center">embedding_2</th>
        <th align="center">embedding_3</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td align="center">0.12</td>
        <td align="center">-1.34</td>
        <td align="center">2.56</td>
    </tr>
    <tr>
        <td align="center">1.05</td>
        <td align="center">0.87</td>
        <td align="center">-0.44</td>
    </tr>
    <tr>
        <td align="center">...</td>
        <td align="center">...</td>
        <td align="center">...</td>
    </tr>
</tbody>
</table>

Each row corresponds to a single data point in the data cloud.

### `labels.csv` format

This file may contain multiple columns, corresponding to the labels defined in the original object. Additional columns can be included, as the selection of labels for plotting is performed later.

For example:

<div align="center">

<table>
<thead>
    <tr>
        <th align="center">label_1</th>
        <th align="center">label_2</th>
        <th align="center">...</th>
        <th align="center">label_n</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td align="center">0</td>
        <td align="center">Neurons</td>
        <td align="center">...</td>
        <td align="center">2.3</td>
    </tr>
    <tr>
        <td align="center">10</td>
        <td align="center">Intestine</td>
        <td align="center">...</td>
        <td align="center">3.4</td>
    </tr>
    <tr>
        <td align="center">...</td>
        <td align="center">...</td>
        <td align="center">...</td>
        <td align="center">...</td>
    </tr>
</tbody>
</table>
</div>

# Loading the data

Once the data are prepared, to import the `.csv` files, go to the two "**Browse**" fields (highlighted by the blue boxes in the image below) in the **Data Input** section of **TRIDENT** and select the files prepared in the steps above.

<p align="center">
  <img src=".\assets\importing_data.png" alt="Importing Data" width="700">
</p>

Finally press the "**Load Headers**" button to move to the labels configuration.