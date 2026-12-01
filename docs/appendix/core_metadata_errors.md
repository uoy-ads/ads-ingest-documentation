Below is a table of errors that the Ingest system may present when uploading the Core Metadata Template.


| Error | Description |
| :---- | :---- |
| Missing “filename” | “Filename” field is empty. |
| “Filename” cannot be more than 4000 characters | “Filename” field is too long. Please restrict to 4000 characters or under. |
| “Filename” contains invalid characters \- must only contain alpha-numeric characters (a-z, A-Z, 0-9), hyphens (-), underscores (\_) and forward slashes (/). | “Filename” field is invalid due to the presence of characters that are not accepted. Please note spaces and ampersands (&) are not valid in filenames. |
| Empty directory in “Filename” | “Filename” field contains an empty directory e.g. MyFiles/Images//trench1.jpg. |
| “Filename” is missing a file extension | “Filename” field is not a directory (doesn’t end with /) and is missing a file extension e.g. MyFiles/Images/trench1. |
| “Filename” has a file extension that is not accepted | “Filename” field contains a file extension that is not in the list of accepted file extensions. Please note geophysics objects containing proprietary file types should be listed as directories. |
| “Filename” has a file extension that is not accepted for the selected “Data Category” | “Filename” field has a file extension that is not in the list of accepted file extensions for the specified “Data Category”. Please note Geophysics objects containing proprietary file types should be listed as directories. |
| "Filename" cannot be a directory for the selected "Data Category" | The “Filename” column contains a directory, however, the selected Data Category does not accept multiple constituent files for an object. |
| “Filename” must be a path relative to the folder you dropped | The “Filename” column must contain a path relative to the folder structure that you dropped into the Ingest system. For example, if you dropped a folder that contained a sub-folder called 'images', then the “Filename” column should contain paths like images/trench1.jpg. |
| “Filename” must use forward slashes (/) to separate directories, not backslashes | The “Filename” column must use forward slashes (/) to separate directories, not backslashes (\). For example, images/trench1.jpg |
| "Filename" cannot use "documentation" as its first-level folder | The first folder in the "Filename" path cannot be called "documentation", as this name is reserved by the Ingest system. Please rename the folder. |
| Duplicate “Filename” found. | The “Filename” column must contain a unique value for each row. |
| Duplicate “Filename” (excluding extension) found | The “Filename” column must contain a unique value for each row, disregarding the file extension. |
| Missing “Data Category” | “Data Category” field is empty. |
| Invalid “Data Category” | “Data Category” field contains a category that is not in the list of valid data categories. |
| Processed raster data is not accepted for the "Geophysics" Data Category. Use "Geographic Information System (GIS)" instead.| File type contains processed raster data (e.g. GeoTIFF) that accompanies a geophysics survey and has been listed under the "Geophysics" Data Category. Please change the "Data Category" for these objects to "Geographic Information System (GIS)". |
| Processed vector data is not accepted for the "Geophysics" Data Category. Use "Vector Graphic" instead. | File type contains processed vector data (e.g. CAD files) that accompanies a geophysics survey and has been listed under the "Geophysics" Data Category. Please change the "Data Category" for these objects to "Vector Graphic". |
| Missing “Title” | “Title” field is empty. |
| “Title” cannot be more than 500 characters | “Title” field is too long. Please restrict to 500 characters or under. |
| “Description” cannot be more than 4000 characters | “Description” field is too long. Please restrict to 4000 characters or under. |
| “Tag” cannot be more than 500 characters | “Tag” field is too long. Please restrict to 500 characters or under. |
| Missing “Creator” | “Creator” field is empty. |
| “Creator” cannot be more than 500 characters | “Creator” field is too long. Please restrict to 500 characters or under. |
| Missing “Copyright Holder” | “Copyright Holder” field is empty. |
| “Copyright Holder” cannot be more than 500 characters | “Copyright Holder” field is too long. Please restrict to 500 characters or under. |
| Missing “Creation History” | “Creation History” field is empty. |
| “Creation History” cannot be more than 500 characters | “Creation History” field is too long. Please restrict to 500 characters or under. |
| “Language” cannot be more than 500 characters | “Language” field is too long. Please restrict to 500 characters or under. |
| Missing “Date File Digitally Created | “Date File Digitally Created” is empty. |
| Invalid “Date File Digitally Created” \- must be in dd/mm/yyyy format | “Date File Digitally Created” is not in dd/mm/yyyy format. See the [Field Guidelines page](https://uoy-ads.github.io/ads-ingest-documentation/cmt/cmt_field_guidelines/#date-file-digitally-created) for more information. |
| A “Technical Metadata” filename is missing a file extension | A filename in the “Technical Metadata” field is missing a file extension, e.g. MyFiles/technical. |
| A “Technical Metadata” filename has a file extension that is not accepted | A file listed in the “Technical Metadata” field has a file extension that is not in the list of accepted file extensions. |
| A “Technical Metadata” filename contains an empty directory | A “Technical Metadata” filename contains an empty directory e.g. MyFiles/Metadata//technical.csv |
| A “Technical Metadata” filename contains invalid characters \- must only contain alpha-numeric characters (a-z, A-Z, 0-9), hyphens (-), underscores (\_) and forward slashes (/) | “Technical Metadata” field is invalid due to the presence of characters that are not accepted.  |
| Technical Metadata file listed in core metadata | The Technical metadata file is listed as a row in the core metadata file and it should only be listed in the "Technical Metadata" column. |
| ‘N’ objects listed with the "Tabular Data" Data Category include only one Technical Metadata file. Databases require a Technical Metadata file and Entity Relationship Diagram. | "N" objects in the "Tabular Data" Data Category have only one file listed in the "Technical Metadata" field. Objects that are databases must contain a technical metadata file and an Entity Relationship Diagram (ERD). Please add the missing file to the "Technical Metadata" field for each affected object. |
| Missing or invalid “Survey Area” | “Data Category” is “Geophysics” and “Survey Area” is either empty or not a valid number. |
