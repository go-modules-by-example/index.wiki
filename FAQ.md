### What assumptions are made in the guides?

Here is an incomplete list:

* You have Go installed 😄 
* You have [`$GOPATH/bin` on your `PATH`](https://golang.org/doc/code.html#GOPATH). As a result, `go install` will place binaries in `$GOPATH/bin` (unless `GOBIN` is set, but we make this explicit where that is the case)