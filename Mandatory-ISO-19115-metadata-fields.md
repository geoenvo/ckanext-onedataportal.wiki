As of November 2021, the following ISO 19115 metadata fields are mandatory for uploaded spatial datasets to pass validation (note: all fields specified below are children under the <gmd:MD_Metadata> node):

1. fileIdentifier (the value should match the file name of the spatial dataset, e.g. use "Batas_Wilayah_Kecamatan_Kota_Balikpapan" as fileIdentifier for "Batas_Wilayah_Kecamatan_Kota_Balikpapan.shp")
```
<gmd:fileIdentifier>
  <gco:CharacterString>Batas_Wilayah_Kecamatan_Kota_Balikpapan</gco:CharacterString>
</gmd:fileIdentifier>
```

2. title
```
<gmd:identificationInfo>
  <gmd:MD_DataIdentification>
    <gmd:citation>
      <gmd:CI_Citation>
        <gmd:title>
          <gco:CharacterString>title</gco:CharacterString>
        </gmd:title>
      </gmd:CI_Citation>
    </gmd:citation>
  </gmd:MD_DataIdentification>
</gmd:identificationInfo>
```

3. language
```
<gmd:identificationInfo>
  <gmd:MD_DataIdentification>
    <gmd:language>
    </gmd:language>
  </gmd:MD_DataIdentification>
</gmd:identificationInfo>
```

4. date
```
<gmd:identificationInfo>
  <gmd:MD_DataIdentification>
    <gmd:citation>
      <gmd:CI_Citation>
        <gmd:date>
        </gmd:date>
      </gmd:CI_Citation>
    </gmd:citation>
  </gmd:MD_DataIdentification>
</gmd:identificationInfo>
```

5. topicCategory
```
<gmd:identificationInfo>
  <gmd:MD_DataIdentification>
    <gmd:topicCategory>
    </gmd:topicCategory>
  </gmd:MD_DataIdentification>
</gmd:identificationInfo>
```

6. abstract
```
<gmd:identificationInfo>
  <gmd:MD_DataIdentification>
    <gmd:abstract>
      <gco:CharacterString>abstract</gco:CharacterString>
    </gmd:abstract>
  </gmd:MD_DataIdentification>
</gmd:identificationInfo>
```

7. contact
```
<gmd:contact>
  <gmd:CI_ResponsibleParty>
  </gmd:CI_ResponsibleParty>
</gmd:contact>
```

8. datestamp
```
<gmd:dateStamp>
</gmd:dateStamp>
```

9. referenceSystemInfo
```
<gmd:referenceSystemInfo>
</gmd:referenceSystemInfo>
```

10. RS_Identifier code
```
<gmd:referenceSystemInfo>
  <gmd:MD_ReferenceSystem>
    <gmd:referenceSystemIdentifier>
      <gmd:RS_Identifier>
        <gmd:code>
          <gco:CharacterString>EPSG:32750</gco:CharacterString>
        </gmd:code>
      </gmd:RS_Identifier>
    </gmd:referenceSystemIdentifier>
  </gmd:MD_ReferenceSystem>
</gmd:referenceSystemInfo>
```

11. dataQualityInfo
```
<gmd:dataQualityInfo>
</gmd:dataQualityInfo>
```
