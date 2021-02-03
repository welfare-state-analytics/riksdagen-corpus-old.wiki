# Curation

Individual corrections to the curation process are appended to [its dedicated manual correction file](https://github.com/welfare-state-analytics/riksdagen-corpus/blob/manual-curation/db/curation/manual.csv). You add the pattern to be matched _verbatim_ in the _pattern_ column, and the text to replace it in the _replacement_ column.

For instance, if you wanted to replace **$ 9. Till bordläggning anmäldes:** with **§ 9. Till bordläggning anmäldes:** in protocol **prot-1921--ak--47**,  you would add the following row to the manual correction file

```
"$ 9. Till bordläggning anmäldes:","§ 9. Till bordläggning anmäldes:",prot-1921--ak--47
```

After you have added the new row and saved the file, the table should look something like this:

[[https://github.com/welfare-state-analytics/riksdagen-corpus/blob/manual-curation/img/curation_manual_file.png|alt=Screenshot of manual.csv]]

but with more rows.

Remember to add the quotation marks as above.

If some error occurs multiple times in several protocols, file an issue in this repository.

# Segmentation

Individual segmentation corrections are appended to [its dedicated manual correction file](https://github.com/welfare-state-analytics/riksdagen-corpus/blob/manual-curation/db/segmentation/manual.csv). You add the pattern to be matched _verbatim_ in the _pattern_ column, the type of the segment in the _type_ column. Add the id of the protocol as well.

Available **types** are:
- speech: transcription of somebody speaking
- note: description of events in contrast with transcribed. These are part of the text body.
- metadata: Mainly dates, protocol names etc. that appear in the margins.

For instance, if you wanted to segment **Herr Svensson i Umeå (parti okänt) yttrade:** as a **note** in protocol **prot-1921--ak--47**, add the following line to the manual correction file

```
"Herr Svensson i Umeå (parti okänt) yttrade:","note",prot-1921--ak--47
```

After you have added the new row and saved the file, the table should look something like this:

[[https://github.com/welfare-state-analytics/riksdagen-corpus/blob/manual-curation/img/segmentation_manual_file.png|alt=Screenshot of manual.csv]]

but with more rows.

If some segmentation error occurs multiple times in several protocols, file an issue in this repository.