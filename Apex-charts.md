## Description
This block supports the creation of any chart from the ApexCharts library. ApexCharts is a modern charting library that provides a wide range of chart types and options. This block allows you to create any chart from the ApexCharts library by providing the data and options for the chart.

## Requirements
This block requires the following libraries:
- apexcharts
- apex.js
    
```html
<script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
<script src="/static/lib/apex.js"></script>
```

## Configuration
see [ApexCharts documentation](https://apexcharts.com/docs/) for full configuration options

## Actions
### updateSeries
```python
{
    "action": "updateSeries",
    "newSeries": [
        {
            "name": "series_name",
            "data": [x, y, z, ...]
        },
        ...
    ],
    "animate": true # optional
}
```
The `updateSeries` action updates the data for the entire chart. This action is synonymous with the [`updateSeries()`](https://apexcharts.com/docs/methods/#updateSeries) method in ApexCharts.

### updateOptions
```python
{
    "action": "updateOptions",
    "newOptions": {
        "options": {...},
        "redrawPaths": false, # optional
        "animate": true, # optional
        "updateSyncedCharts": true # optional
    }
}
```
The `updateOptions` action updates the options for the entire chart. This action is synonymous with the [`updateOptions()`](https://apexcharts.com/docs/methods/#updateOptions) method in ApexCharts.

### appendSeries
```python
{
    "action": "appendSeries",
    "newSeries": [
        {
            "name": "series_name",
            "data": [x, y, z, ...]
        },
        ...
    ],
    "animate": true # optional
}
```

The `appendSeries` action appends new series to the existing chart. This action is synonymous with the [`appendSeries()`](https://apexcharts.com/docs/methods/#appendSeries) method in ApexCharts.

### appendData
```python
{
    "action": "appendData",
    "newData": [
        {
            "data": [x, y, z, ...],
        },
        ...
    ]
}
```
The `appendData` action appends new data to the existing series in the chart. This action is synonymous with the [`appendData()`](https://apexcharts.com/docs/methods/#appendData) method in ApexCharts.

## Functions
The object returned by the `apexchart` block has all the methods available in the ApexCharts library. You can call these methods directly on the object to interact with the chart. See the [methods](https://apexcharts.com/docs/methods/) for more information.

## Example
this example is also available as a demo
```html
<div id="chart" style="max-width: 800px"></div>

  <script>
    var options = {
      chart: {
        type: 'line'
      },
      series: [{
        data: []
      }]
    };

    let chart = apexchart('chart', options)
    connect_block(chart, 'apex')
  </script>
```

```python
@event("init")
def init(ctx, e):
    fire_global("random", None)
    
@event("connect")
def connect(ctx, e):
    emit('apex', {
        "action": "updateSeries",
        "newSeries": [{
            "name": "Random",
            "data": [random.randint(0, 100) for i in range(10)]
        }]
    })
    
    
@event("random")
def random_event(ctx, e):
    emit('apex', {
        "action": "appendData",
        "newData": [{
            "data": [random.randint(0, 100)],
        }]
    })
    ctx.fire("random", None, delay=1)
```