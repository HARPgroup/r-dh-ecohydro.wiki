Calculating 7Q10 and Monthly Low Flow Stats
Format as "zoo"

````
# timeseries library
library('zoo');
# needed for all HARP IHA flow stats
library('IHA');
# needed for 7q10
library(PearsonDS);
# dat - is a list of data values (obtained by parsing HSPF or USGS output or whatever)
datv<-as.vector(dat)  # stores the data as a vector
# in this example we have a column named "thisdate" but any column name should work
datv$thisdate <- as.POSIXct(datv$thisdate)
# zoo is a time series formatting routine that produces
#  you tell zoo what your flow column name is and what the date column name is and it 
#  returns something that IHA undserstands as a flow time series
flows <- zoo(datv[,flow_column_name, sep="_")], order.by = datv$thisdate);

x7q10 = round(fn_iha_7q10(flows),2);
alf = round(fn_iha_mlf(flows, 8),2);

````