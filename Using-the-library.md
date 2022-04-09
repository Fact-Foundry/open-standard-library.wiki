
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

Working with [Delimited](https://github.com/kupokev/open-standard-library/wiki/Working-With-Delimited-Files) files

Working with [Open Document Standard](https://github.com/kupokev/open-standard-library/wiki/Working-With-Open-Document-Standard) files

Working with Open Office XML files
