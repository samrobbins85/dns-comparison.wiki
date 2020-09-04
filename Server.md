This page displays the results of predone calculations on open source datasets.

This takes in CSVs of a specific format, you can see an example of a file [here](https://github.com/samrobbins85/dns-comparison/blob/master/public/output_results_31_08.csv), it will then display it in graphs.

## Papaparse

The CSVs are parsed using [papaparse](https://www.papaparse.com/), this has exceptional flexibility of which files it can take in, being able to process both local files and files from URLs, both of which are demonstrated in the application.

An example of it being used for uploaded files can be seen here

```js
function FileChange(event) {
		setFileName(event.target.files[0].name);
		Papa.parse(event.target.files[0], {
			complete: function (results) {
				setFileOutput(results);
			},
		});
	}
```

## ChartJS

The charts are created using [ChartJS](https://www.chartjs.org/), you can see a default configuration below:

```js
{
	labels: [
		"Quad 9",
		"Quad 9 Noblock",
		"Google",
		"Cloudflare Safe",
		"Cloudflare",
		"OpenDNS",
		"Ultra Recursive",
	],
	datasets: [
		{
		        label: "Blocks",
		        backgroundColor: "rgba(255,99,132,0.2)",
			borderColor: "rgba(255,99,132,1)",
			borderWidth: 1,
			hoverBackgroundColor: "rgba(255,99,132,0.4)",
			hoverBorderColor: "rgba(255,99,132,1)",
			data: [0, 0, 0, 0, 0, 0, 0],
		},
	],
}
```

In the `labels` section you could add additional DNS services and in the `datasets` section you can change the appearance of the graph

This data is then passed to a React component in the following way

```jsx
<Bar data={chart} options={scale} height={100} />
```

`scale` is another object to ensure the bar charts start at 0

```js
const scale = {
	maintainAspectRatio: true,
	scales: {
		yAxes: [
			{
				ticks: {
					beginAtZero: true,
				},
			},
		],
	},
};
```

When a user wants to view the data from a different perspective, side effects like the following are used:

```js
useEffect(() => {
	if (sources) {
		let initial = { ...sourcechart };
		initial.datasets[0].data = sources[source].slice(2);
		setSourceChart(initial);
	}
}, [source]);
```

This takes the initial chart configuration and changes the data to some new data



