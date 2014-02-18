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
|                                     | user  | system | total | real   |
|-------------------------------------|-------|--------|-------|--------|
| RestClient:_sync_(small)            | 2.81  | 0.15   | 2.96  | 1.444  |
| HTTParty:_sync_(small)              | 1.72  | 0.14   | 1.86  | 0.958  |
| Typhoeus:_sync_(small)              | 1.4   | 0.06   | 1.46  | 0.869  |
| HTTPClient:_sync_(small)            | 1.81  | 0.04   | 1.85  | 0.976  |
| Manticore:_sync_(small)             | 0.95  | 0.04   | 0.99  | 0.66   |
|                                     | user  | system | total | real   |
| RestClient:_sync_(medium)           | 1.63  | 0.06   | 1.69  | 0.883  |
| HTTParty:_sync_(medium)             | 0.76  | 0.1    | 0.86  | 0.575  |
| Typhoeus:_sync_(medium)             | 0.68  | 0.02   | 0.7   | 0.521  |
| HTTPClient:_sync_(medium)           | 1.15  | 0.06   | 1.21  | 0.743  |
| Manticore:_sync_(medium)            | 0.84  | 0.01   | 0.85  | 0.443  |
|                                     | user  | system | total | real   |
| RestClient:_sync_(large)            | 1.23  | 0.05   | 1.28  | 1.014  |
| HTTParty:_sync_(large)              | 0.9   | 0.14   | 1.04  | 0.76   |
| Typhoeus:_sync_(large)              | 0.7   | 0.09   | 0.79  | 0.563  |
| HTTPClient:_sync_(large)            | 2.11  | 0.23   | 2.34  | 1.09   |
| Manticore:_sync_(large)             | 0.6   | 0.1    | 0.7   | 0.463  |
|                                     | user  | system | total | real   |
| RestClient:_sync_(very_large)       | 0.89  | 0.01   | 0.9   | 0.861  |
| HTTParty:_sync_(very_large)         | 0.53  | 0.17   | 0.7   | 0.466  |
| Typhoeus:_sync_(very_large)         | 0.36  | 0.09   | 0.45  | 0.358  |
| HTTPClient:_sync_(very_large)       | 1.36  | 0.23   | 1.59  | 0.704  |
| Manticore:_sync_(very_large)        | 0.14  | 0.07   | 0.21  | 0.215  |
|                                     | user  | system | total | real   |
| RestClient:_sync_(x_large)          | 8.46  | 0.2    | 8.66  | 7.841  |
| HTTParty:_sync_(x_large)            | 2.55  | 0.69   | 3.24  | 2.799  |
| Typhoeus:_sync_(x_large)            | 2.05  | 0.76   | 2.81  | 2.603  |
| HTTPClient:_sync_(x_large)          | 5.89  | 1.69   | 7.58  | 4.676  |
| Manticore:_sync_(x_large)           | 0.92  | 1.06   | 1.98  | 1.925  |
|                                     | user  | system | total | real   |
| RestClient:_gzip_(small)            | 0.61  | 0.05   | 0.66  | 0.615  |
| HTTParty:_gzip_(small)              | 0.56  | 0.04   | 0.6   | 0.596  |
| Typhoeus:_gzip_(small)              | 0.39  | 0.01   | 0.4   | 0.366  |
| HTTPClient:_gzip_(small)            | 0.94  | 0.03   | 0.97  | 0.65   |
| Manticore:_gzip_(small)             | 0.52  | 0.01   | 0.53  | 0.355  |
|                                     | user  | system | total | real   |
| RestClient:_gzip_(medium)           | 0.62  | 0.07   | 0.69  | 0.637  |
| HTTParty:_gzip_(medium)             | 0.62  | 0.05   | 0.67  | 0.645  |
| Typhoeus:_gzip_(medium)             | 0.4   | 0.04   | 0.44  | 0.378  |
| HTTPClient:_gzip_(medium)           | 0.85  | 0.03   | 0.88  | 0.595  |
| Manticore:_gzip_(medium)            | 0.45  | 0.02   | 0.47  | 0.33   |
|                                     | user  | system | total | real   |
| RestClient:_gzip_(large)            | 1.01  | 0.08   | 1.09  | 0.966  |
| HTTParty:_gzip_(large)              | 0.96  | 0.08   | 1.04  | 0.95   |
| Typhoeus:_gzip_(large)              | 0.62  | 0.04   | 0.66  | 0.563  |
| HTTPClient:_gzip_(large)            | 1.08  | 0.06   | 1.14  | 0.929  |
| Manticore:_gzip_(large)             | 0.56  | 0.03   | 0.59  | 0.495  |
|                                     | user  | system | total | real   |
| RestClient:_gzip_(very_large)       | 0.94  | 0.01   | 0.95  | 0.856  |
| HTTParty:_gzip_(very_large)         | 0.96  | 0      | 0.96  | 0.855  |
| Typhoeus:_gzip_(very_large)         | 0.53  | 0.01   | 0.54  | 0.503  |
| HTTPClient:_gzip_(very_large)       | 0.94  | 0.01   | 0.95  | 0.875  |
| Manticore:_gzip_(very_large)        | 0.46  | 0      | 0.46  | 0.433  |
|                                     | user  | system | total | real   |
| RestClient:_gzip_(x_large)          | 9.75  | 0.28   | 10.03 | 8.161  |
| HTTParty:_gzip_(x_large)            | 8.91  | 0.22   | 9.13  | 7.947  |
| Typhoeus:_gzip_(x_large)            | 4.45  | 0.13   | 4.58  | 4.358  |
| HTTPClient:_gzip_(x_large)          | 8.81  | 0.16   | 8.97  | 8.195  |
| Manticore:_gzip_(x_large)           | 4.51  | 0.1    | 4.61  | 4.256  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_plain_(small)       | 4.11  | 1.27   | 5.38  | 4.017  |
| Manticore:_async_plain_(small)      | 3.46  | 0.44   | 3.9   | 1.69   |
|                                     | user  | system | total | real   |
| Typhoeus:_async_plain_(medium)      | 3.05  | 1.09   | 4.14  | 3.774  |
| Manticore:_async_plain_(medium)     | 2.76  | 0.45   | 3.21  | 1.403  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_plain_(large)       | 5.62  | 1.48   | 7.1   | 4.62   |
| Manticore:_async_plain_(large)      | 5.58  | 1      | 6.58  | 2.046  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_plain_(very_large)  | 3.84  | 0.95   | 4.79  | 3.079  |
| Manticore:_async_plain_(very_large) | 1.1   | 1.1    | 2.2   | 0.768  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_plain_(x_large)     | 55.93 | 7.13   | 63.06 | 34.609 |
| Manticore:_async_plain_(x_large)    | 39.71 | 12.03  | 51.74 | 15.652 |
|                                     | user  | system | total | real   |
| Typhoeus:_async_gzip_(small)        | 1.84  | 1.18   | 3.02  | 3.382  |
| Manticore:_async_gzip_(small)       | 1.26  | 0.39   | 1.65  | 0.839  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_gzip_(medium)       | 1.96  | 1.17   | 3.13  | 3.513  |
| Manticore:_async_gzip_(medium)      | 1.64  | 0.37   | 2.01  | 0.918  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_gzip_(large)        | 3.74  | 1.25   | 4.99  | 4.889  |
| Manticore:_async_gzip_(large)       | 3.33  | 0.39   | 3.72  | 1.429  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_gzip_(very_large)   | 4.25  | 0.26   | 4.51  | 4.176  |
| Manticore:_async_gzip_(very_large)  | 4.72  | 0.25   | 4.97  | 1.451  |
|                                     | user  | system | total | real   |
| Typhoeus:_async_gzip_(x_large)      | 75.23 | 1.23   | 76.46 | 47.373 |
| Manticore:_async_gzip_(x_large)     | 74.91 | 1.32   | 76.23 | 22.613 |
***
![](//i.imgur.com/yLqCCt0.png)
***
![](//i.imgur.com/ujivcn6.png)
***
![](//i.imgur.com/e16SECF.png)
***
![](//i.imgur.com/h88eOkg.png)
***
![](//i.imgur.com/u2mY13G.png)
***
![](//i.imgur.com/mMH2G5k.png)
***
![](//i.imgur.com/75wly3C.png)
***
![](//i.imgur.com/BIyB6dU.png)
***
![](//i.imgur.com/u6qp9vD.png)
***
![](//i.imgur.com/HPYfm6D.png)
***
![](//i.imgur.com/EGoeW43.png)
***
![](//i.imgur.com/sPfkjoe.png)
***
![](//i.imgur.com/RzuAXXj.png)
***
![](//i.imgur.com/HQlrsUr.png)
***
![](//i.imgur.com/X2QAjlf.png)
***
![](//i.imgur.com/c2N5SMD.png)
***
![](//i.imgur.com/K8aMKLu.png)
***
![](//i.imgur.com/IfYcVWI.png)
***
![](//i.imgur.com/K1JYAYh.png)
***
![](//i.imgur.com/s3v2Rzp.png)