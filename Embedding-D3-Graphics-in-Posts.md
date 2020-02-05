### D3 Graphics
The Javascript library [D3.js](https://d3js.org/), also referred to as Data-Driven Documents, is a great tool for producing dynamic, interactive data visualizations in web browsers. This page is a quick guide to embedding custom D3 graphics in WordPress. 

To embed D3 graphics in a WordPress post, select `Add Block > Formatting > Custom HTML`. Within the HMTL block, add something like:

```html
<div id="some-id"></div>

<script> 
  /* insert D3 code */
</script>
```
The current version of D3 used by BPR is v5.12.0. If errors occur, be sure to check up-to-date documentation to ensure that method names are correct for this version. 

### Example of donut chart
```html
<div id="donut"></div>

<script>

/* start donut charts */
var donut = (function (one) {
  var width = 400,
    height = 400,
    radius = 200
  colors = d3.scaleOrdinal()
    .range(['#e8e8e8', '#1dafd3']);

  var piedata = [{
    label: "One",
    value: 50
  }, {
    label: "Two",
    value: 30
  }, ]

  var pie = d3.pie()
  .value(function (d) {
    return d.value;
  })

  var arc = d3.arc()
    .innerRadius(radius - 100)
    .outerRadius(radius)

  var donutChart = d3.select('#donut').append('svg')
    .attr('width', width)
    .attr('height', height)
    .append('g')
    .attr('transform', 'translate(' + (width - radius) + ',' + (height - radius) + ')')
    .selectAll('path').data(pie(piedata))
    .enter().append('g')
    .attr('class', 'slice')

  var slices1 = d3.selectAll('g.slice')
    .append('path')
    .attr('fill', function (d, range) {
      return colors(range);
    })

  .attr('d', arc)
}) ();

</script>
```

Example source: https://getflywheel.com/layout/how-to-add-charts-to-your-wordpress-site-using-d3-js/

