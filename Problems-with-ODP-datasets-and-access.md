This page lists various issues with ODP datasets and data access.

# Datasets

## ESA Ocean Colour Climate Change Initiative (Ocean_Colour_cci)
Ambiguous temporal coverage.
~~See [272](https://github.com/CCI-Tools/cate-core/issues/272)~~ **FIXED**

## esacci.CLOUD.mon.L3C.CLD_PRODUCTS.AVHRR.multi-platform.AVHRR-AM.2-0.r1
`lat` and `lon` coordinates variables have not identical values in all data files.
See [#279](https://github.com/CCI-Tools/cate-core/issues/279)

## esacci.GHG.satellite-orbit-frequency.L2.CO2.multi-sensor.multi-platform.VARIOUS.v2-1c.r1
Sounder measurements.
See [#268](https://github.com/CCI-Tools/cate-core/issues/268)

## esacci.CLOUD.day.L3U.CLD_PRODUCTS.multi-sensor.Envisat.MERISAATSR_ENVISAT.1-0.r1
Missing!
See [#338](https://github.com/CCI-Tools/cate-core/issues/338)

## esacci.OC...L3S...r2
All on the CSW available oc-cci dataset are in sinusoidal format. Gridded data is only available on the FTP.

# Data Access

## [SSL: CERTIFICATE_VERIFY_FAILED] when accessing ESA ODP via HTTPS
See [#64](https://github.com/CCI-Tools/cate-core/issues/64)