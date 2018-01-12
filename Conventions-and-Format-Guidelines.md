# Introduction
While not critical in your web scraping endeavors, proper and consistent formatting is expected both your scripts and the files they output. Doing so can save the time of fellow employees in their attempts to parse your data and interpret your code. 

# Code Convention

# Output Formatting

## File Type
Unless otherwise stated, all raw data files are to be in .csv format. This can be achieved through use of the 'pandas' or scrapy's built in export capabilities 
`data_frame = pandas.DataFrame.from_records(to_save)
data_frame.to_csv('Example-1-Raw.csv')`
`scrapy crawl MySpider -o Example-1-Raw.csv`

## File Naming

## Headers