
![A diagram showing how Fast Updater parses and executes changes. Step 1: Download and parse .xlsx files from the Fast Changes website. Step 2: Process new headings by searching the repository for the string of characters to replace. Then replace the string with the URI. Step 3: Search the repository for outdated labels that need to be modified and replace the old labels with the new ones. Step 4: Send staff a list of any split and deprecated headings in the repository that require intervention.](https://raw.githubusercontent.com/UVicLibrary/fast_update/main/docs/FASTUpdater.jpg)

## Step 1: Download and Parse Changes
Hit the [FAST Changes webpage](http://fast.oclc.org/fastChanges/) and parse the HTML for links to the relevant Excel files. Then download the files and parse them for applicable changes.

### Associated Files
* [XlsxParser](https://github.com/UVicLibrary/fast_update/blob/main/app/models/fast_update/xlsx_parser.rb)
* [DownloadXlsxFilesJob](https://github.com/UVicLibrary/fast_update/blob/main/app/jobs/fast_update/download_xlsx_files_job.rb)
* [ParseChangesJob](https://github.com/UVicLibrary/fast_update/blob/main/app/jobs/fast_update/parse_changes_job.rb)

## Step 2: Handle New Headings

## Step 3: Handle Modified Headings

## Step 4: Handle Split and Deprecated Headings