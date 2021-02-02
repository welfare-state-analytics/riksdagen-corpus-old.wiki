# Curation

Individual corrections are appended to db/curation/manual.csv. You add the pattern to be matched _verbatim_ in the _pattern_ column, and the text to replace it in the _replacement_ column.

For instance, if you wanted to replace **$ 9. Till bordläggning anmäldes:** with **§ 9. Till bordläggning anmäldes:**, you would add the following row to _manual.csv_

```
"$ 9. Till bordläggning anmäldes:","§ 9. Till bordläggning anmäldes:",1920,2020,
```

If some error occurs multiple times in several protocols, file an issue in this repository.

# Segmentation

Individual segmentation corrections are appended to db/segmentation/manual.csv. You add the pattern to be matched _verbatim_ in the _pattern_ column, the type of the segment in the _type_ column. Additionally, add person id in the _person_ column if that's applicable.

For instance, if you wanted to match **Herr Svensson i Umeå (inget parti) yttrade:** 

```
"Herr Svensson i Umeå (inget parti) yttrade:","speech","per_svensson_id1234"
```

If some segmentation error occurs multiple times in several protocols, file an issue in this repository.