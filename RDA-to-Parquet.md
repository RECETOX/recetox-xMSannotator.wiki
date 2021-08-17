These are simple instructions how to convert `RDA` file containing annotation database (used in xMSannotator) to `parquet` format.

The important steps are defining `filter_keys` and `target_keys`, which are vectors containing keywords to be selected and subsequently renamed, in the respective order.

### R version:

```R
save_parquet <- function(data, filename) {
  invisible(arrow::write_parquet(data, filename))
}

load_rda <- function(filename) {
  get(load(filename))
}

convert_rda_to_parquet <- function(rda, filter_keys, target_keys) {
  target_data <- rda[filter_keys]
  names(target_data) <- target_keys
  return(target_data)
}

rda <- load_rda("filename.rda")
filter_keys <- c("Name", "InChiKey", "Formula", "MonoisotopicMass")
target_keys <- c("iupac_name", "iupac_inchikey", "molecular_formula", "monoisotopic_mass")
result <- convert_rda_to_parquet(rda, filter_keys, target_keys)
save_parquet(result, "filename.parquet")

```