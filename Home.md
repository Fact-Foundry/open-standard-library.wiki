# Welcome to the open-standard-library wiki!

Open Standard Library is a library to read and create open standard documents as well as other common spreadsheet formats such as comma and tab delimited files. 

The following file types are either supported or are planning support. 

| # | File Type | Generator | Importer |
| --- | --- | --- | --- |
| 1 | Comma Delimited (csv) | Done | Done |
| 2 | Open Document Standard (ods) | Started | Not Started |
| 3 | Open Office XML (xlsx) | Started | Not Started |
| 4 | Tab Delimited (txt) | Not Started | Not Started |


## Using the Library

This library uses a Workbook model created in the Spreadsheet service that is implemented through the interface ISpreadsheet. 

```
await using (var spreadsheet = host.Services.GetService<ISpreadsheet>())
{
    var workbook = spreadsheet.Workbook;

    ...
}
```

Once the Workbook model has been populated, the library can convert this model to different file types. The following sections show examples of how to use each one. 

Workbooks can also be turned into a 2D array using the following code. 

```
await using (var spreadsheet = host.Services.GetService<ISpreadsheet>())
{
    var workbook = spreadsheet.Workbook;

    // Converts the first sheet to a 2D array
    var sheet1 = workbook.Sheets.First().ToArray();
}
```