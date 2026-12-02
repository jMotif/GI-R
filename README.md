# GI-R (archived)

**Superseded by [jmotif-R](https://github.com/jMotif/jmotif-R).** This was a
2016 prototype of a RePair grammar-inference R package (`GI` 0.0.1). Its only
function, `str_to_repair_grammar()`, lives on in the `jmotif` package on
[CRAN](https://cran.r-project.org/package=jmotif), rewritten, leak-fixed and
tested:

```r
install.packages("jmotif")
jmotif::str_to_repair_grammar("abc abc cba cba bac xxx abc abc cba cba bac")
```
