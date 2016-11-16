Currently, RME manually maps 'file' results to file extensions, using simple if blocks in bash. 

Short term, this could be refactored to use arrays and minimize the amount of logic involved. 

Longterm, if 'file' successfully implements extensions as metadata, this could be simplified to mapping the results to the known extension for the file.