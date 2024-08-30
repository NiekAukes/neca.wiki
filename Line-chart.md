## Description
This block is used to display data in a line chart. useful for categorical data.
## Requirements
This block requires the following libraries:
- chart.js
- linechart.js

```html	
<script src="/static/lib/chart.js"></script>
<script src="/static/lib/linechart.js"></script>
```

## Configuration
```js
{
    data: {...}
    options: {...}
}
```

`data`: the data to display in the chart, in the format specified by [chart.js](https://www.chartjs.org/docs/latest/charts/line.html)

`options`: the options to use for the chart, in the format specified by [chart.js](https://www.chartjs.org/docs/latest/charts/line.html#dataset-properties).

## Actions
### set
```python
{
    "action": "set",
    "value": [category, value]
}
```

sets the value for a specific category.

### add
```python
{
    "action": "add",
    "value": [category, value]
}
```

Adds the value to the current value for a specific category.

### reset
```python
{
    "action": "reset",
}
```

Resets the data for the specified series to the initial value specified in the data config (if given).

### data
```python
{
    "action": "data",
    "value": ... # same as the data config
}
```
Sets the entire data for the chart. This will replace the current data.

### remove
```python
{
    "action": "remove",
    "category": "category_name" 
}
```
Removes the specified category from the data.

## Example
This example is also available as a demo
```html
<div style="height: 400px; overflow: hidden">
    <canvas id="myChart"></canvas>
</div>

<script>
    let chart = linechart('myChart', {
        data: {
            labels: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
            datasets: [{
                label: 'My First Dataset',
                data: [12, 19, 3, 5, 2, 3],
                backgroundColor: [
                    'rgba(255, 99, 132, 0.2)',
                ],
                borderColor: [
                    'rgba(255, 99, 132, 1)',
                ],
                borderWidth: 1
            }]
        },
        options: {
            scales: {
                y: {
                    beginAtZero: true
                }
            },
            responsive: true,
        }
    });
    
    connect_block(chart, 'linechart')
</script>
```

```
emit("linechart", {
    "action": "set",
    "value": ["Sunday", 10]
})

emit("linechart", {
    "action": "add",
    "value": ["Monday", 20]
})
```


### Result
![linechart](https://github.com/NiekAukes/eca2/assets/46373454/171d889b-3d62-49b0-a804-30dee0175499)
![linechart_update](https://github.com/NiekAukes/eca2/assets/46373454/4820b947-a70c-4df1-9c55-4d86964bab45)
