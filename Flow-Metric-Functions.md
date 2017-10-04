Calculating 7Q10 and Monthly Low Flow Stats
Format as "zoo"


    library('zoo'`)
    library('IHA')
    library(PearsonDS)
    datv<-as.vector(dat)  # stores the data as a vector     `
    datv$thisdate <- as.POSIXct(datv$thisdate)
    flows <- zoo(datv[,paste(varname, runid, sep="_")], order.by = datv$thisdate);

    x7q10 = round(fn_iha_7q10(flows),2);
    alf = round(fn_iha_mlf(flows, 8),2);

