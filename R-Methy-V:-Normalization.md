The Minfi package has several possible normalization functions, depending on which method you prefer.

- Perform a normalization, using one of the available methods. One is more suitable than another based on the dataset, use the MDS plot to support your choice. Put your normalized data in a variable named minfi.norm. If your chosen normalization method does not perform background correction, first perform BC using `preprocessNoob()`.
Put your normalized data in a variable named `minfi.norm`.
- If your chosen normalization function also performs a background correction, which BC method is used?

**Note:** 

Because of a bug in minfi, if you use `preprocessNoob` followed by `preprocessQuantile` you need to add the following:

```r
myMinfiBC@preprocessMethod <- c(rg.norm = sprintf("Noob, dyeCorr=%s", TRUE))
```
where `myMinfiBC` contains the background corrected data.

### Questions:

6. Minfi also has functions to check the gender of each sample, `plotSex()` and `getSex()`. Apply these functions to your myMinfiPP object and compare to your sample sheet. The `plotSex()` function will give an error message, find out why.
7. Which normalization method did you use with `minfi`?

***
### Next: [Analysis](https://github.com/bcfgothenburg/HT18/wiki/R-Methy-VI:-Analysis)  
### Previous: [Quality Control](https://github.com/bcfgothenburg/HT18/wiki/R-Methy-IV:-Quality-Control)
