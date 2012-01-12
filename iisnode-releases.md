# iisnode releases

## downloads
* [iisnode for iis 7 express (webmatrix)](http://go.microsoft.com/?linkid=9784329)
* [iisnode for iis 7 (x64)](http://go.microsoft.com/?linkid=9784331)
* [iisnode for iis 7 (x86)](http://go.microsoft.com/?linkid=9784330)
* [other downloads](https://github.com/windowsazure/iisnode/downloads)

## getting started
Follow instructions in the [readme](https://github.com/tjanczuk/iisnode/blob/master/README.md). 

## new in v0.1.15
* support for friendly HTTP 200 dev errors with capture of node.exe stdout and stderr output [#55] (https://github.com/tjanczuk/iisnode/issues/55)
* enabled access to IIS server variables from node.js application (among other things, one can access the name of the authenticated user) [#87] (https://github.com/tjanczuk/iisnode/issues/87)
* support for X-Forwarded-For header [#94](https://github.com/tjanczuk/iisnode/issues/94)

## new in v0.1.14
* support for HTTP 1.0 requests [#109](https://github.com/tjanczuk/iisnode/issues/109)
* simplified support for multi-core machines (equivalent of cluster functionality) [#129](https://github.com/tjanczuk/iisnode/issues/129)
* support for auto-recycle when application dependencies are updated [#58](https://github.com/tjanczuk/iisnode/issues/58)
* fixed handling of empty HTTP request headers [#131](https://github.com/tjanczuk/iisnode/issues/131)
* improved diagnostics of configuration issues [#128](https://github.com/tjanczuk/iisnode/issues/128)
* configuration of named pipe connection pool [#124](https://github.com/tjanczuk/iisnode/issues/124)
* added [many new performance tests](https://github.com/tjanczuk/iisnode/tree/master/test/performance)