# Introduction
While not critical in your web scraping endeavors, proper and consistent formatting is expected both your scripts and the files they output. Doing so can save the time of fellow employees in their attempts to parse your data and interpret your code. 

# Code Convention

# Output Formatting

## File Type
Unless otherwise stated, all raw data files are to be in .csv format to avoid accidental deletion of raw data from future pruning of the data set.   This can be achieved through use of pandas:

    data_frame = pandas.DataFrame.from_records(to_save)
    data_frame.to_csv('Example-1-Raw.csv')

or scrapy's built in export features `scrapy crawl MySpider -o Example-1-Raw.csv`. 

## File Naming
Raw data uploads should follow this general naming convention: "(Name of firm/directory scraped)-1-Raw" 

If scraping multiple data sets within the same company be sure to differentiate each output file.

**Example:** For the file from scraping Douglas Elliman's commercial real estate division a proper file name would be "DouglasElliman_Commercial-1-Raw.csv" or "Elliman_Commercial-1-Raw.csv"

## Headers
When forming 