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