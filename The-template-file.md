- [Common columns for events](#common-columns-for-events)
- [Common columns for datasets](#common-columns-for-datasets)
- [Data model columns](#data-model-columns)

# The template file

The template file is an excel file which contains the mapping information to correlate the columns in the spreadsheet with the metadata in the DHIS2 system.

The file has many pages; however, only the Data Entry page should be edited. The other pages contain internal information for Bulk Load.

![thetemplatefile/Untitled.png](thetemplatefile/Untitled.png)

The "Data Entry" page contains columns that don't depend on the data model or the columns representing the data model.

![thetemplatefile/Untitled%201.png](thetemplatefile/Untitled%201.png)

## Common columns for events

- **Organisation unit**: Select one of the existing OU or enter a new one. Excel will complain if you add a new one.
- **Latitude-Longitude**: Useful to add extra information about the OU, particularly when it is not in the system.
- **Reporting institution:** Complete if the data comes from an institution.
- **Event ID:** Usually this field is empty: DHIS2 will assign the event ID to the event when importing. If the template is prepopulated with data, all this data comes with an Event ID
- **Biossay date:** Fecha del evento.

## Common columns for datasets

- **Organisation unit**
- **Period**
- **CO_RA_Data_Sources**

![thetemplatefile/Untitled%202.png](thetemplatefile/Untitled%202.png)

## Data model columns

The rest of the columns are particular to each data model, and the fields representing option sets contain dropdowns to select elements.
***
<img align="left" width="32" height="32" src="icons/warning.png">

*Validation for a *dropdown* in Excel is not mandatory. That is, you can still type an option not available in the dropdown list. The cell will display an error, and you can still save the file; however, it will produce an error when importing the data into DHIS2.*

***


![thetemplatefile/Untitled%203.png](thetemplatefile/Untitled%203.png)