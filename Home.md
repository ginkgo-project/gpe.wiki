Overview of "[Ginkgo]{.smallcaps} Performance Explorer" {#sec:web-app-overview}
=======================================================

This section provides a step-by-step user tutorial of
[[GPE](https://ginkgo-project.github.io/gpe/)]{.smallcaps}. Hands-on
experience is enabled by accessing
[[GPE](https://ginkgo-project.github.io/gpe/)]{.smallcaps} on
[Ginkgo]{.smallcaps}'s GitHub pages.[^2] For those interested in
extending the capabilities of the web application, the source code is
also available on GitHub[^3] under the MIT license.

\centering
![The performance result selection pop-up
dialog.[]{label="fig:pop-up"}](./graphics/data-select-pop-up.png){#fig:pop-up
width="\columnwidth"}

\centering
``` {style="jsonata" gobble="4"}
    [{
        "name": "A",
        "file": "path/to/A.json"
    }, {
        "name": "B",
        "file": "path/to/B.json"
    }]
    
```

\centering
![Raw performance results
viewer.[]{label="fig:raw-data"}](./graphics/raw-data.png){#fig:raw-data
width="\columnwidth"}

The web application is divided into three components, as shown in
Figure [\[fig:web-app\]](#fig:web-app){reference-type="ref"
reference="fig:web-app"}. On the top left (and marked in red) is the
*data selection dialog*. The dialog is used to retrieve the raw
performance data from the performance repository. Clicking on the
"Select result files" control opens a multiple select pop--up dialog
listing available performance data. By default, the application uses
[Ginkgo]{.smallcaps}'s performance data repository[^4] to populate the
list of available performance result files. However, an alternative
performance database location (e.g. containing performance data for a
different library) can be provided via the "Performance root URL". The
value of this control can be changed, and after clicking the download
button on the right of the control,
[[GPE](https://ginkgo-project.github.io/gpe/)]{.smallcaps} will try to
read the `list.json` file from the provided URL. This file lists the
names and locations of the performance results. For example, if a
database contains two data files located at
"`http://example.com/data/path/to/A.json`" and
"`http://example.com/data/path/to/B.json`," then a "`list.json`" file
with content as shown in
Figure [\[fig:example-list-json\]](#fig:example-list-json){reference-type="ref"
reference="fig:example-list-json"} has to be available at
"`http://example.com/data/list.json`". Afterwards, the "Performance root
URL" in [[GPE](https://ginkgo-project.github.io/gpe/)]{.smallcaps} is
changed to `http://example.com/data`, and the application will retrieve
the data from the chosen location. Once the performance results are
loaded, they can be viewed in the "Results" tab of the *data and plot
viewer* (the blue box on the right-hand side in
Figure [\[fig:web-app\]](#fig:web-app){reference-type="ref"
reference="fig:web-app"}). An example of raw data that is retrieved by
[[GPE](https://ginkgo-project.github.io/gpe/)]{.smallcaps} is shown in
Figure [\[fig:raw-data\]](#fig:raw-data){reference-type="ref"
reference="fig:raw-data"}. All accessed result files are combined into
one single JSON array of objects. Each object consist of properties such
as the name and relative path to the result file, as well as its
content.

\centering
``` {style="jsonata" gobble="4"}
    content.{
        "sparsity": problem.(nonzeros / rows),
        "performance": 2 * problem.nonzeros /
                       spmv.csr.time
    }
    
```

\centering
![Transformed data
viewer.[]{label="fig:transformed-data"}](./graphics/transformed-data.png){#fig:transformed-data
width="\columnwidth"}

Collecting useful insights from raw performance data is usually
difficult, and distinct values need to be combined or aggregated before
drawing conclusions. This is enabled by providing a script in the
*transformation script editor*, marked with a green box on the left
bottom in Figure [\[fig:web-app\]](#fig:web-app){reference-type="ref"
reference="fig:web-app"}. For example, the data in
Figure [\[fig:raw-data\]](#fig:raw-data){reference-type="ref"
reference="fig:raw-data"} shows raw performance data of various sparse
matrix-vector multiplication kernels (SpMV) on a set of matrices from
the SuiteSparse matrix collection. It may be interesting to analyze how
the performance of the CSR-based SpMV kernel depends on the average
number of nonzeros per row. Neither of these quantities is available in
the raw performance data. However, by following the tree of properties
"`content > problem > nonzeros`", "`content > problem > rows`" and
"`content > spmv > csr > time`", the total number of nonzeros in a
matrix, the number of rows in a matrix, and the runtime of the CSR SpMV
kernel can be derived. Since these are the only quantities needed to
generate the comparison of interest, the transformation script editor
can be used to write a suitable JSONata script[^5]; see
Figure [\[lst:sparsity-perf-script\]](#lst:sparsity-perf-script){reference-type="ref"
reference="lst:sparsity-perf-script"}. The script is in real-time
applied to the input data, and the result is immediately available in
the "Transformed" tab of the *data and plot viewer*, as shown on
Figure [\[fig:transformed-data\]](#fig:transformed-data){reference-type="ref"
reference="fig:transformed-data"}.

\centering
``` {style="jsonata" gobble="4"}
    ($transformed := content.{
      "sparsity": problem.(nonzeros / rows),
      "performance": 2*problem.nonzeros /
                     spmv.csr.time
    }; {
      "type": "scatter",
      "data" : {
        "datasets": [{
          "label": "CSR",
          "data": $transformed.{
            "x": sparsity,
            "y": performance
          },
          "backgroundColor": "hsl(38,93%,54%)"
        }]
      }
    })
    
```

\centering
![Plot generated by the example script given in
Figure [\[lst:plot-script\]](#lst:plot-script){reference-type="ref"
reference="lst:plot-script"}.[]{label="fig:plot"}](./graphics/plot.png){#fig:plot
width="\columnwidth"}

The missing step is the visualization of the performance data. For that
purpose, the data has to be transformed into a format that is readable
for Chart.js, i.e. it has to be a Chart.js configuration object (as
described in the Chart.js documentation[^6]).
Figure [\[lst:plot-script\]](#lst:plot-script){reference-type="ref"
reference="lst:plot-script"} provides a minimal extension of the script
to generate a Chart.js configuration object. The visualized data is then
available in the "Plot" tab of the *data and plot viewer*; see
Figure [\[fig:plot\]](#fig:plot){reference-type="ref"
reference="fig:plot"}.

For first-time users, or to get a quick glance of the library's
performance, we provide a set of predefined JSONata scripts which can be
used to obtain some performance visualizations without learning the
language. These can be accessed from the "Select an example" dropdown
menu of the transformation script editor. By default, the example
scripts are retrieved from the [Ginkgo]{.smallcaps} performance data
repository. However, the script location can be modified in the same way
like the dataset location.