# Mandelbrot set C++11 Threads

## Experiments for Ubuntu: ##

### Device specification: ###

<table>
<tr><th colspan="2">Ubuntu 19.10</th></tr>
<tr><th>processor:</th><td>Intel Core i5-7360U 2.30 GHz</td></tr>
<tr><th>threads num:</th><td>4</td></tr>
<tr><th>compiler:</th><td>g++ 9.2.1</td></tr>
</table>

### Results (average results of 3 tests): ###

<table>
  <col>
  <colgroup span="2"></colgroup>
  <colgroup span="2"></colgroup>
  <tr>
<td></td>
    <th colspan="2" scope="colgroup">Time by threads num [s]</th>
  </tr>
  <tr>
<th>iterations</th>
    <th scope="col">2</th>
    <th scope="col">4</th>
</tr>
  <tr>
    <th scope="row">200</th>
    <td>0.135853</td>
    <td>0.13486</td>
</tr>
  <tr>
    <th scope="row">2000</th>
    <td>1.588557</td>
    <td>1.27477</td>
</tr>
  <tr>
    <th scope="row">4000</th>
    <td>3.533457</td>
    <td>2.18125</td>
</tr>
</table>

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

<table>
  <col>
  <colgroup span="2"></colgroup>
  <colgroup span="2"></colgroup>
  <tr>
<td></td>
    <th colspan="2" scope="colgroup">Time by threads num [s]</th>
  </tr>
  <tr>
<th>iterations</th>
    <th scope="col">2</th>
    <th scope="col">4</th>
</tr>
  <tr>
    <th scope="row">200</th>
    <td>0.136596</td>
    <td>0.140828</td>
</tr>
  <tr>
    <th scope="row">2000</th>
    <td>0.969226</td>
    <td>1.070254</td>
</tr>
  <tr>
    <th scope="row">4000</th>
    <td>1.915573</td>
    <td>1.971873</td>
</tr>
</table>