# Services

* ESA CCI ESGF at CEDA: https://esgf-index1.ceda.ac.uk/search/esacci-ceda/ (see example 1)
* The ESGF Search RESTful API : https://www.earthsystemcog.org/projects/cog/esgf_search_restful_api
* ESA CCI CSW at CEDA: http://csw1.cems.rl.ac.uk/geonetwork-CEDA/srv/eng/csw-CEDA-CCI (see example 2)
* ESA CCI Vocabulary server at CEDA: http://vocab-test.ceda.ac.uk/

# Tools

* ESGF Python client - a python API to the ESGF search service - https://github.com/ESGF/esgf-pyclient
* synda data replication tool: https://github.com/Prodiguer/synda/


## Example 1
This is an example ESGF search query which returns a JSON serialisation: 

    https://esgf-index1.ceda.ac.uk/esg-search/search/?offset=0&limit=10000&type=Dataset&replica=false&latest=true&project=esacci&cci_project=GHRSST&facets=project%2Ccci_project%2Ctime_frequency%2Cprocessing_level%2Cdata_type%2Csensor_id%2Cplatform_id%2Cproduct_string%2Cproduct_version%2Crealization%2Cvariable%2Cvariable_long_name%2Ccf_standard_name%2Cdata_node&format=application%2Fsolr%2Bjson

## Example 2

    http://esgf-index1.ceda.ac.uk/esg-search/search/?offset=0&limit=10000&type=File&replica=false&dataset_id=esacci.OC.day.L3S.RRS.multi-sensor.multi-platform.MERGED.1-0.r1.v20160704%7Cesgf-data1.ceda.ac.uk&format=application%2Fsolr%2Bjson

## Example 3

    curl -H "Content-type: application/xml" -d '<?xml version="1.0" encoding="UTF-8"?> <csw:GetRecords xmlns:csw="http://www.opengis.net/cat/csw/2.0.2" service="CSW" version="2.0.2" resultType="results" outputSchema="http://www.isotc211.org/2005/gmd">
    <csw:Query typeNames="csw:Record">
    <csw:ElementName>/gmd:MD_Metadata</csw:ElementName>
    <csw:Constraint version="1.1.0">
              <Filter xmlns="http://www.opengis.net/ogc" xmlns:gml="http://www.opengis.net/gml">
                  <And>
                      <PropertyIsEqualTo>
                          <PropertyName>keywordUri</PropertyName>
                          <Literal>http://vocab-test.ceda.ac.uk/collection/cci/procLev/proc_level4</Literal>
                       </PropertyIsEqualTo>
                       <Or>
                          <PropertyIsEqualTo>
                              <PropertyName>keywordUri</PropertyName>
                              <Literal>http://vocab-test.ceda.ac.uk/collection/cci/ecv/cciecv_fire</Literal>
                          </PropertyIsEqualTo>
                          <PropertyIsEqualTo>
                              <PropertyName>keywordUri</PropertyName>
                              <Literal>http://vocab-test.ceda.ac.uk/collection/cci/ecv/cciecv_seaIce</Literal>
                          </PropertyIsEqualTo>
                       </Or>
                  </And>
              </Filter>
          </csw:Constraint>
      </csw:Query>
    </csw:GetRecords>' http://csw1.cems.rl.ac.uk/geonetwork-CEDA/srv/eng/csw-CEDA-CCI