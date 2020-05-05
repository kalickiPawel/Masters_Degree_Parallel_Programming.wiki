# Large size matrix multiplication C++11 Threads #

| Matrix size | Threads num |
|:---:|:----:|
| 4000 | 4 |

## Experiments for Ubuntu: ##

### Device specification: ###

<table>
<tr><th colspan="2">Ubuntu 19.10</th></tr>
<tr><th>processor:</th><td>Intel Core i5-7360U 2.30 GHz</td></tr>
<tr><th>threads num:</th><td>4</td></tr>
<tr><th>compiler:</th><td>g++ 9.2.1</td></tr>
</table>

### Results (average results of 3 tests): ###

#### without threads - sequentially ####

<table>
<tr><th>Operation</th><th>Time [s]</th></tr>
<tr><th>AxB</th><td>27.9495000</td></tr>
<tr><th>AxB' with transpose time</th><td>27.9027667</td></tr>
<tr><th>AxB' without transpose time</th><td>27.5211333</td></tr>
</table>

#### with threads - parallel ####

<table>
<tr><th>Operation</th><th>Time [s]</th></tr>
<tr><th>AxB</th><td>6.82374</td></tr>
<tr><th>AxB' with transpose time</th><td>9.19393</td></tr>
<tr><th>AxB' without transpose time</th><td>6.74780</td></tr>
</table>

#### Conclusions ####

<p>Was observed about four-fold (as many as there are threads) reduction in the time taken to complete the operations using threads. B-matrix transposition reduce the time taken to complete the operations but slightly. If the time of transposition process would be included to time taken to complete the operations time the results will deteriorate.</p>

## Experiments for MacOS: ##

### Device specification: ###

<table>
<tr><th colspan="2">MacBook Pro (Retina, 13-inch, Early 2015)</th></tr>
<tr><th>processor:</th><td>2,7 Hz Dual-Core Intel Core i5</td></tr>
<tr><th>memory:</th><td>8GB 1867 MHz DDR3</td></tr>
<tr><th>cores num:</th><td>2</td></tr>
<tr><th>threads num:</th><td>4</td></tr>
<tr><th>compiler:</th><td>clang++ 11.0.0 -std=gnu++14 libc++ with C++11 support</td></tr>
</table>

### Results (average results of 3 tests): ###

#### without threads - sequentially ####

<table>
<tr><th>Operation</th><th>Time [s]</th></tr>
<tr><th>AxB</th><td>389.541666</td></tr>
<tr><th>AxB' with transpose time</th><td>371.020333</td></tr>
<tr><th>AxB' without transpose time</th><td>372.299666</td></tr>
</table>

#### with threads - parallel ####

<table>
<tr><th>Operation</th><th>Time [s]</th></tr>
<tr><th>AxB</th><td>103.6710000</td></tr>
<tr><th>AxB' with transpose time</th><td>96.7163333</td></tr>
<tr><th>AxB' without transpose time</th><td>98.6590000</td></tr>
</table>

#### Conclusions ####

<p>Was observed about four-fold (as many as there are threads) reduction in the time taken to complete the operations using threads. B-matrix transposition reduce the time taken to complete the operations but slightly.</p>
