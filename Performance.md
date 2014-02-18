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

## Synchronous, Uncompressed
### Synchronous download of 500 1kb uncompressed files
![Synchronous download of 500 1kb uncompressed files](//i.imgur.com/b9vx9l8.jpg)

### Synchronous download of 500 10kb uncompressed files
![Synchronous download of 500 10kb uncompressed files](//i.imgur.com/6OhNXCr.jpg)

### Synchronous download of 500 100kb uncompressed files
![Synchronous download of 500 100kb uncompressed files](//i.imgur.com/HV8qkkd.jpg)

### Synchronous download of 100 1000kb uncompressed files
![Synchronous download of 100 1000kb uncompressed files](//i.imgur.com/Z7SbGmC.jpg)

### Synchronous download of 100 10000kb uncompressed files
![Synchronous download of 100 10000kb uncompressed files](//i.imgur.com/3JeEcqP.jpg)

## Synchronous, Compressed
### Synchronous download of 500 1kb gzipped files
![Synchronous download of 500 1kb gzipped files](//i.imgur.com/2KI0zBa.jpg)

### Synchronous download of 500 10kb gzipped files
![Synchronous download of 500 10kb gzipped files](//i.imgur.com/IKqUbU1.jpg)

### Synchronous download of 500 100kb gzipped files
![Synchronous download of 500 100kb gzipped files](//i.imgur.com/tPr5P35.jpg)

### Synchronous download of 100 1000kb gzipped files
![Synchronous download of 100 1000kb gzipped files](//i.imgur.com/sITPdPr.jpg)

### Synchronous download of 100 10000kb gzipped files
![Synchronous download of 100 10000kb gzipped files](//i.imgur.com/8lXuOzU.jpg)

## Parallel, Uncompressed
### Parallel download of 500 1kb uncompressed files
![Parallel download of 500 1kb uncompressed files](//i.imgur.com/PGezOof.jpg)

### Parallel download of 500 10kb uncompressed files
![Parallel download of 500 10kb uncompressed files](//i.imgur.com/vhkIjT5.jpg)

### Parallel download of 500 100kb uncompressed files
![Parallel download of 500 100kb uncompressed files](//i.imgur.com/38aWQkr.jpg)

### Parallel download of 100 1000kb uncompressed files
![Parallel download of 100 1000kb uncompressed files](//i.imgur.com/ZQ7Jyc3.jpg)

### Parallel download of 100 10000kb uncompressed files
![Parallel download of 100 10000kb uncompressed files](//i.imgur.com/uw3SbWp.jpg)

## Parallel, Compressed
### Parallel download of 500 1kb gzipped files
![Parallel download of 500 1kb gzipped files](//i.imgur.com/BmmjHOt.jpg)

### Parallel download of 500 10kb gzipped files
![Parallel download of 500 10kb gzipped files](//i.imgur.com/73hXHZb.jpg)

### Parallel download of 500 100kb gzipped files
![Parallel download of 500 100kb gzipped files](//i.imgur.com/moucJyR.jpg)

### Parallel download of 100 1000kb gzipped files
![Parallel download of 100 1000kb gzipped files](//i.imgur.com/8E8QMgC.jpg)

### Parallel download of 100 10000kb gzipped files
![Parallel download of 100 10000kb gzipped files](//i.imgur.com/p2gWmxk.jpg)