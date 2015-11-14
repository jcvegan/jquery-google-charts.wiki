For using this plugin, just follow this instructions:

* First, load the script. Simply by adding
```
<script src="../jquery.googleCharts.js"></script>
```

* Then, just need to start the plugin with selector
```
$('#myFirstChart').googleChart(options);
```

This are the options

<table class="table table-striped">
<thead><tr><th>Option</th><th>Description</th></tr></thead>
<tbody>
<tr><td>chartType</td><td>Set the chart you want to draw. The name is the same as the googe chart name. Like 'PieChart' or 'BarChart'</td></tr>
<tr><td>chartOptions</td><td>Set the option for drawing the charts. See more info on Google Developer Guide</td></tr>
<tr><td>dataOptions</td><td>Here you define the data you want to display. Here you don't have to specify the DataTable structure.</td></tr>
<tr><td>loaderOptions</td><td>Set the configuration for loading google api</td></tr>
<tr><td class="tab">loaderOptions.version</td><td>version to load from google loader</td></tr>
<tr><td class="tab">loaderOptions.packages</td><td>Array of packages to load</td></tr>
</tbody>
<style>
.tab{ padding-left:.5em;}
</style>
<table>