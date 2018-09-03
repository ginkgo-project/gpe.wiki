<span class="smallcaps">Ginkgo</span> Performance Explorer User Guide
=====================================================================

This section provides a step-by-step user tutorial of <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span>.
Hands-on experience is enabled by accessing <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span> on
<span class="smallcaps">Ginkgo</span>’s GitHub pages.[2] For those
interested in extending the capabilities of the web application, the
source code is also available on GitHub[3] under the MIT license.

<figure>
<img src="./assets/img/data-select-pop-up.png" alt="The performance result selection pop-up dialog." id="fig:pop-up" /><figcaption>The performance result selection pop-up dialog.<span label="fig:pop-up"></span></figcaption>
</figure>    [{
            "name": "A",
            "file": "path/to/A.json"
        }, {
            "name": "B",
            "file": "path/to/B.json"
        }]
        

<figure>
<img src="./assets/img/raw-data.png" alt="Raw performance results viewer." id="fig:raw-data" /><figcaption>Raw performance results viewer.<span label="fig:raw-data"></span></figcaption>
</figure>The web application is divided into three components, as shown
in
Figure <a href="#fig:web-app" data-reference-type="ref" data-reference="fig:web-app">[fig:web-app]</a>.
On the top left (and marked in red) is the *data selection dialog*. The
dialog is used to retrieve the raw performance data from the performance
repository. Clicking on the “Select result files” control opens a
multiple select pop–up dialog listing available performance data. By
default, the application uses <span class="smallcaps">Ginkgo</span>’s
performance data repository[4] to populate the list of available
performance result files. However, an alternative performance database
location (e.g. containing performance data for a different library) can
be provided via the “Performance root URL”. The value of this control
can be changed, and after clicking the download button on the right of
the control, <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span>
will try to read the `list.json` file from the provided URL. This file
lists the names and locations of the performance results. For example,
if a database contains two data files located at
“`http://example.com/data/path/to/A.json`” and
“`http://example.com/data/path/to/B.json`,” then a “`list.json`” file
with content as shown in
Figure <a href="#fig:example-list-json" data-reference-type="ref" data-reference="fig:example-list-json">[fig:example-list-json]</a>
has to be available at “`http://example.com/data/list.json`”.
Afterwards, the “Performance root URL” in <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span> is
changed to `http://example.com/data`, and the application will retrieve
the data from the chosen location. Once the performance results are
loaded, they can be viewed in the “Results” tab of the *data and plot
viewer* (the blue box on the right-hand side in
Figure <a href="#fig:web-app" data-reference-type="ref" data-reference="fig:web-app">[fig:web-app]</a>).
An example of raw data that is retrieved by <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span> is
shown in
Figure <a href="#fig:raw-data" data-reference-type="ref" data-reference="fig:raw-data">[fig:raw-data]</a>.
All accessed result files are combined into one single JSON array of
objects. Each object consist of properties such as the name and relative
path to the result file, as well as its content.

        content.{
            "sparsity": problem.(nonzeros / rows),
            "performance": 2 * problem.nonzeros /
                           spmv.csr.time
        }
        

<figure>
<img src="./assets/img/transformed-data.png" alt="Transformed data viewer." id="fig:transformed-data" /><figcaption>Transformed data viewer.<span label="fig:transformed-data"></span></figcaption>
</figure>Collecting useful insights from raw performance data is usually
difficult, and distinct values need to be combined or aggregated before
drawing conclusions. This is enabled by providing a script in the
*transformation script editor*, marked with a green box on the left
bottom in
Figure <a href="#fig:web-app" data-reference-type="ref" data-reference="fig:web-app">[fig:web-app]</a>.
For example, the data in
Figure <a href="#fig:raw-data" data-reference-type="ref" data-reference="fig:raw-data">[fig:raw-data]</a>
shows raw performance data of various sparse matrix-vector
multiplication kernels (SpMV) on a set of matrices from the SuiteSparse
matrix collection. It may be interesting to analyze how the performance
of the CSR-based SpMV kernel depends on the average number of nonzeros
per row. Neither of these quantities is available in the raw performance
data. However, by following the tree of properties
“`content > problem > nonzeros`”, “`content > problem > rows`” and
“`content > spmv > csr > time`”, the total number of nonzeros in a
matrix, the number of rows in a matrix, and the runtime of the CSR SpMV
kernel can be derived. Since these are the only quantities needed to
generate the comparison of interest, the transformation script editor
can be used to write a suitable JSONata script[5]; see
Figure <a href="#lst:sparsity-perf-script" data-reference-type="ref" data-reference="lst:sparsity-perf-script">[lst:sparsity-perf-script]</a>.
The script is in real-time applied to the input data, and the result is
immediately available in the “Transformed” tab of the *data and plot
viewer*, as shown on
Figure <a href="#fig:transformed-data" data-reference-type="ref" data-reference="fig:transformed-data">[fig:transformed-data]</a>.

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
        

<figure>
<img src="./assets/img/plot.png" alt="Plot generated by the example script given in Figure [lst:plot-script]." id="fig:plot" /><figcaption>Plot generated by the example script given in Figure <a href="#lst:plot-script" data-reference-type="ref" data-reference="lst:plot-script">[lst:plot-script]</a>.<span label="fig:plot"></span></figcaption>
</figure>The missing step is the visualization of the performance data.
For that purpose, the data has to be transformed into a format that is
readable for Chart.js, i.e. it has to be a Chart.js configuration object
(as described in the Chart.js documentation[6]).
Figure <a href="#lst:plot-script" data-reference-type="ref" data-reference="lst:plot-script">[lst:plot-script]</a>
provides a minimal extension of the script to generate a Chart.js
configuration object. The visualized data is then available in the
“Plot” tab of the *data and plot viewer*; see
Figure <a href="#fig:plot" data-reference-type="ref" data-reference="fig:plot">[fig:plot]</a>.

For first-time users, or to get a quick glance of the library’s
performance, we provide a set of predefined JSONata scripts which can be
used to obtain some performance visualizations without learning the
language. These can be accessed from the “Select an example” dropdown
menu of the transformation script editor. By default, the example
scripts are retrieved from the <span class="smallcaps">Ginkgo</span>
performance data repository. However, the script location can be
modified in the same way like the dataset location.

<table>
<tbody>
<tr class="odd">
<td style="text-align: center;"><pre style="jsonata" data-gobble="4"><code>    $formats := $data.spmv~&gt;$keys();
    $counts  := $formats~&gt;$map(function ($v) {
      $data.optimal[spmv = $v]~&gt;$count()
    });
    {
      &quot;type&quot;: &quot;bar&quot;,
      &quot;data&quot;: {
        &quot;labels&quot;: $formats,
        &quot;datasets&quot;: [{ &quot;data&quot;: $counts }]
      },
      &quot;options&quot;: { &quot;scales&quot;: { &quot;yAxes&quot;: [{
        &quot;ticks&quot;: { &quot;beginAtZero&quot;: true }
      }]}}
    }
    </code></pre></td>
<td style="text-align: center;"><img src="./assets/img/best-format.png" alt="image" /></td>
</tr>
</tbody>
</table>

cc

        $getColor := function($n, $id) {
          "hsl(" & $floor(360 * $id / $n)
                 & ",40%,55%)"
        };

        $formats := $data.spmv~>$keys();
        $plot_data := $formats~>$map(function($v, $i) {{
          "label": $v,
          "data": $data.{
            "x": problem.nonzeros,
            "y": 2 * problem.nonzeros /
                 (spmv~>$lookup($v)).time
          },
          "backgroundColor":
            $formats~>$count()~>$getColor($i)
        }});

        {
          "type": "scatter",
          "data": { "datasets": $plot_data },
          "options": { "scales": { "xAxes": [{
            "type": "logarithmic"
          }]}}
        }
        

&

<img src="./assets/img/nonzeros-performance2.png" alt="image" />

Examples
========

To conclude the presentation of <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span>,
we demonstrate its ability in analyzing performance data. The goal is
not to analyze every aspect of the data in detail, but to show several
(more complex) visualizations of a dataset, and the workflow to generate
them. To that end, we look at the performance of <span
class="smallcaps">Ginkgo</span>’s SpMV kernels on the entire Suite
Sparse matrix collection . Even though the whole dataset contains
results for various architectures, we exclusively focus on the
performance of <span class="smallcaps">Ginkgo</span>’s CUDA executor on
a K20Xm GPU. Thus, as a first step, the results are filtered to include
only this architecture:

    $data := content[dataset.(
      system = "K20Xm" and executor = "cuda")]

In the following visualization examples we particularly focus on how to
realize the data transformations needed to extract interesting data. The
specific visualization configurations to generate appealing plots
(including the labeling of the axes, the color selection, etc.), are
well-documented and easy to integrate . The full JSONata scripts used to
generate the graphs in this section are available as templates in the
example script selector of <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span>.

Fastest matrix format
---------------------

In a first example, we identify the “best” SpMV kernel by inspecting the
number of problems for which that particular kernel is the fastest. To
that end, we first extract the list of available kernels. Then, we split
the list of matrices into sublists, where every sublist contains the
matrices for which one of the kernels is the fastest. From this
information, the numbers can be accumulated and arranged in a Chart.js
configuration object. The JSONata script and the resulting plot are
given in
Figure <a href="#fig:best-format" data-reference-type="ref" data-reference="fig:best-format">[fig:best-format]</a>.

A more detailed analysis
------------------------

The results in
Figure <a href="#fig:best-format" data-reference-type="ref" data-reference="fig:best-format">[fig:best-format]</a>
provide a summery, but no details about the generality of the kernels.
Each kernel “wins” for a portion of matrices, but it is impossible to
say which kernel to choose for a specific matrix. Since the SpMV kernel
performance usually depends on the number of nonzeros in the matrix, we
next visualize the performance of the distinct SpMV kernels depending on
the nonzero count. From the technical point of view, different SpMV
kernels have to be identified in the set, and the relevant data has to
be extracted from the dataset as shown on the left side in
Figure <a href="#fig:nonzeros-performance" data-reference-type="ref" data-reference="fig:nonzeros-performance">[fig:nonzeros-performance]</a>.
To distinguish the performance of the distinct SpMV kernels data in the
scatter plot, we encode the kernels using different colors. This is
realized via a script that defines a helper `$getColor` function which
selects a set of color codes that are equally-distant in the color
wheel.

Figure <a href="#fig:nonzeros-performance" data-reference-type="ref" data-reference="fig:nonzeros-performance">[fig:nonzeros-performance]</a>
reveals more details about the performance of the distinct SpMV kernels.
Inside the <span
class="smallcaps">[GPE](https://ginkgo-project.github.io/gpe/)</span>
application, the points representing distinct kernels can be activated
and deactivated by clicking on the appropriate label in the legend. We
note that this plot contains about 15,000 individual data points
( &gt; 3, 000 test matrices, 5 SpMV kernels), which makes the
interactive analysis very resource-demanding.

<table>
<tbody>
<tr class="odd">
<td style="text-align: center;"><pre style="jsonata" data-gobble="4"><code>    $plot_data := $data[problem.nonzeros &gt; 100000].{
      &quot;x&quot;: problem.row_distribution.(
            $sqrt(variance) / median),
      &quot;y&quot;: spmv.(csr.time / coo.time)
    };
    {
      &quot;type&quot;: &quot;scatter&quot;,
      &quot;data&quot;: { &quot;datasets&quot;: [{
          &quot;label&quot;: &quot;COO is faster&quot;,
          &quot;data&quot;: $plot_data[y &gt;= 1],
          &quot;backgroundColor&quot;: &quot;hsl(0,40%,55%)&quot;
        }, {
          &quot;label&quot;: &quot;CSR is faster&quot;,
          &quot;data&quot;: $plot_data[y &lt; 1],
          &quot;backgroundColor&quot;: &quot;hsl(120,40%,55%)&quot;
      }]},
      &quot;options&quot;: { &quot;scales&quot;: {
        &quot;xAxes&quot;: [{ &quot;type&quot;: &quot;logarithmic&quot; }],
        &quot;yAxes&quot;: [{ &quot;type&quot;: &quot;logarithmic&quot; }]
      }}
    }
    </code></pre></td>
<td style="text-align: center;"><img src="./assets/img/coo-vs-csr.png" alt="image" /></td>
</tr>
</tbody>
</table>

Comparison of CSR and COO formats
---------------------------------

From comparing the performance of the CSR and the COO kernel in
Figure <a href="#fig:nonzeros-performance" data-reference-type="ref" data-reference="fig:nonzeros-performance">[fig:nonzeros-performance]</a>,
we conclude that the CSR format achieves better peak performance than
COO. However, the COO performance seems more consistent as (for large
enough matrices), it never drops below 5 GFLOP/s. This suggest that
there exist matrices for which the CSR kernel is not suitable. We may
assume that load balancing plays a role, and the regularity of matrices
having a strong impact on the performance of the CSR kernel. Indeed, the
CSR kernel distributes the matrix rows to the distinct threads, which
can result in significant load imbalance for irregular matrices. The COO
kernel efficiently adapts to irregular sparsity patterns by balancing
the nonzeros among the threads .

To analyze this aspect, we create a scatter plot that relates the
speedup of COO over CSR to the “sparsity imbalance of the matrices.” We
derive this metric as the ratio between the standard deviation and the
arithmetic mean of the nonzero-per-row distribution. We expect to see a
slowdown (speedup smaller than one) for problems with low irregularity,
and a speedup (larger than one) for problems with higher irregularity.
The previous analysis in
Figure <a href="#fig:nonzeros-performance" data-reference-type="ref" data-reference="fig:nonzeros-performance">[fig:nonzeros-performance]</a>
included problems that are too small to generate useful performance
data. In response, we restrict the analysis to problems containing at
least 100, 000 nonzeros. The script for realizing the performance
comparison and the resulting graph indicating the validity of the
assumption are given in
Figure <a href="#fig:csr-coo-speedup" data-reference-type="ref" data-reference="fig:csr-coo-speedup">[fig:csr-coo-speedup]</a>.

[1] The authors would like to thank the BSSw and the xSDK community
efforts, in particular Mike Heroux and Lois Curfman McInnes, for
promoting guidelines for a healthy software life cycle.

[2] <https://ginkgo-project.github.io/gpe/>

[3] <https://github.com/ginkgo-project/gpe>

[4] [github.com/ginkgo-project/ginkgo-data](github.com/ginkgo-project/ginkgo-data)

[5] Full JSONata user guide describing the syntax in detail is available
at <https://docs.jsonata.org>

[6] <https://www.chartjs.org/docs/latest/getting-started/usage.html>
