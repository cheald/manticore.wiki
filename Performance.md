Since all the heavy lifting is done in compiled Java, it should be no surprise that Manticore is very fast.

[ruby_http_benchmark](https://github.com/cheald/ruby_http_benchmark) was used to compare throughput for various frameworks, including:

* Manticore
* Typhoeus
* HTTPClient
* HTTParty
* rest-client

The benchmark was invoked with `-J-Djruby.jit.threshold=10 -J-Djruby.jit.max=-1` to cause methods to JIT quickly, and performs several hundred passes in various scenarios, including:

* Synchronous download of 1k, 10k, 100k, 1000k, and 10,000k files, both gzipped and plaintext
* Asynchronous download of 1k, 10k, 100k, 1000k, and 10,000k files, both gzipped and plaintext, at a concurrency rate of 8.

Results were collected as gnuplot graphs and the 90th percentile of requests charted as boxplots to illustrate their standard maxima, minima, average, and outliers.

These results were performed against a local server. A proper benchmark would test against remote servers, but it's somewhat rude to go download several GB of data every time one wants to test a code change. :)

The local server was nginx with uncompressed and pre-compressed files served via the gzip_static module. ulimits were relaxed to ensure that there would be no concurrency issues. The tests were run on an AWS EC2 c3.xlarge.

***
|                                     | ms     |
|-------------------------------------|--------|
| RestClient: sync (small)            | 1.444  |
| HTTParty: sync (small)              | 0.958  |
| Typhoeus: sync (small)              | 0.869  |
| HTTPClient: sync (small)            | 0.976  |
| Manticore: sync (small)             | 0.66   |
|                                     |        |
| RestClient: sync (medium)           | 0.883  |
| HTTParty: sync (medium)             | 0.575  |
| Typhoeus: sync (medium)             | 0.521  |
| HTTPClient: sync (medium)           | 0.743  |
| Manticore: sync (medium)            | 0.443  |
|                                     |        |
| RestClient: sync (large)            | 1.014  |
| HTTParty: sync (large)              | 0.76   |
| Typhoeus: sync (large)              | 0.563  |
| HTTPClient: sync (large)            | 1.09   |
| Manticore: sync (large)             | 0.463  |
|                                     |        |
| RestClient: sync (very large)       | 0.861  |
| HTTParty: sync (very large)         | 0.466  |
| Typhoeus: sync (very large)         | 0.358  |
| HTTPClient: sync (very large)       | 0.704  |
| Manticore: sync (very large)        | 0.215  |
|                                     |        |
| RestClient: sync (x large)          | 7.841  |
| HTTParty: sync (x large)            | 2.799  |
| Typhoeus: sync (x large)            | 2.603  |
| HTTPClient: sync (x large)          | 4.676  |
| Manticore: sync (x large)           | 1.925  |
|                                     |        |
| RestClient: gzip (small)            | 0.615  |
| HTTParty: gzip (small)              | 0.596  |
| Typhoeus: gzip (small)              | 0.366  |
| HTTPClient: gzip (small)            | 0.65   |
| Manticore: gzip (small)             | 0.355  |
|                                     |        |
| RestClient: gzip (medium)           | 0.637  |
| HTTParty: gzip (medium)             | 0.645  |
| Typhoeus: gzip (medium)             | 0.378  |
| HTTPClient: gzip (medium)           | 0.595  |
| Manticore: gzip (medium)            | 0.33   |
|                                     |        |
| RestClient: gzip (large)            | 0.966  |
| HTTParty: gzip (large)              | 0.95   |
| Typhoeus: gzip (large)              | 0.563  |
| HTTPClient: gzip (large)            | 0.929  |
| Manticore: gzip (large)             | 0.495  |
|                                     |        |
| RestClient: gzip (very large)       | 0.856  |
| HTTParty: gzip (very large)         | 0.855  |
| Typhoeus: gzip (very large)         | 0.503  |
| HTTPClient: gzip (very large)       | 0.875  |
| Manticore: gzip (very large)        | 0.433  |
|                                     |        |
| RestClient: gzip (x large)          | 8.161  |
| HTTParty: gzip (x large)            | 7.947  |
| Typhoeus: gzip (x large)            | 4.358  |
| HTTPClient: gzip (x large)          | 8.195  |
| Manticore: gzip (x large)           | 4.256  |
|                                     |        |
| Typhoeus: async plain (small)       | 4.017  |
| Manticore: async plain (small)      | 1.69   |
|                                     |        |
| Typhoeus: async plain (medium)      | 3.774  |
| Manticore: async plain (medium)     | 1.403  |
|                                     |        |
| Typhoeus: async plain (large)       | 4.62   |
| Manticore: async plain (large)      | 2.046  |
|                                     |        |
| Typhoeus: async plain (very large)  | 3.079  |
| Manticore: async plain (very large) | 0.768  |
|                                     |        |
| Typhoeus: async plain (x large)     | 34.609 |
| Manticore: async plain (x large)    | 15.652 |
|                                     |        |
| Typhoeus: async gzip (small)        | 3.382  |
| Manticore: async gzip (small)       | 0.839  |
|                                     |        |
| Typhoeus: async gzip (medium)       | 3.513  |
| Manticore: async gzip (medium)      | 0.918  |
|                                     |        |
| Typhoeus: async gzip (large)        | 4.889  |
| Manticore: async gzip (large)       | 1.429  |
|                                     |        |
| Typhoeus: async gzip (very large)   | 4.176  |
| Manticore: async gzip (very large)  | 1.451  |
|                                     |        |
| Typhoeus: async gzip (x large)      | 47.373 |
| Manticore: async gzip (x large)     | 22.613 |
***
![](//i.imgur.com/kPM0liU.png)
***
![](//i.imgur.com/ZLgxAEs.png)
***
![](//i.imgur.com/Jh7gGmN.png)
***
![](//i.imgur.com/nYPyacw.png)
***
![](//i.imgur.com/wz2GJsy.png)
***
![](//i.imgur.com/1bAbxHX.png)
***
![](//i.imgur.com/wXl17gK.png)
***
![](//i.imgur.com/BWcLJRC.png)
***
![](//i.imgur.com/Q1RwOcK.png)
***
![](//i.imgur.com/CFGP4no.png)
***
![](//i.imgur.com/0dRkokU.png)
***
![](//i.imgur.com/QR71ubb.png)
***
![](//i.imgur.com/oEwhjjq.png)
***
![](//i.imgur.com/s3jK6p0.png)
***
![](//i.imgur.com/pG8YekG.png)
***
![](//i.imgur.com/wlFEZgq.png)
***
![](//i.imgur.com/gCk0kz2.png)
***
![](//i.imgur.com/x4fIzI7.png)
***
![](//i.imgur.com/nd23gjJ.png)
***
![](//i.imgur.com/0K07qhm.png)