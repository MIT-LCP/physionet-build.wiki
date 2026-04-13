# Install Oracle to work with R on Ubuntu

> **Note:** Things will probably change a lot before someone has use for this. There was a lot of troubleshooting to get it to work. It is recommended **not** to set `ORACLE_HOME`, but instead set `OCI_LIB` and `OCI_INC` after installing the RPM versions of the OCI and OCI SDK.

---

## Install OCI

Download from: http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html

---

## Get ROracle from CRAN

Download from: https://cran.r-project.org/web/packages/ROracle/index.html

---

## How to run a query

```r
library(ROracle)
drv <- dbDriver("Oracle")

host <- "polya.ecg.mit.edu"
port <- 1521

connect.string <- paste(
  "(DESCRIPTION=",
  "(ADDRESS=(PROTOCOL=tcp)(HOST=", host, ")(PORT=", port, "))",
  "(CONNECT_DATA=(SERVICE_NAME=", host, ")))",
  sep=""
)

con <- dbConnect(drv, username = "YYYY", password = "XXXX", dbname = connect.string)

query1 <- dbSendQuery(con, "SELECT * FROM EICU_V1.ALLERGY WHERE rownum < 10")
dat <- fetch(query1)
```