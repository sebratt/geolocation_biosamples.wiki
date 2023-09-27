Welcome to the geolocation_biosamples wiki!

**The Global “Supply Chain” of Scientific Datasets: BioSamples of Genomic Data in NCBI's GenBank **
Data Collection: Scrape data from BioSamples. Find out if papers on BioSample and BioProject are already linked?
If not: Scrape BioSamples and BioProject data (using Selenium?) for as many GenBank records as possible. 
Store BioSamples and BioProject Data on server; link to GenBank records if possible.


**Data Analysis:** Calculate to what extent is there alignment between the genetic sample country of origin and the authors of the associated publication? 
Analyze the location of the sample from 1992-2021 have the locations changed? 


**RQ**:
* Who are the industry vs academia vs etc collaborators on these? 
* Genomics has become a commercialized affair. The supply chain includes industry as well as academics. 
* Who funds the projects with high misalignment? Use NIH ExPoRter data
* Who is the funder of biosamples? 
* Who is the PI on the grant of the funding? (See NIH ExPorteR data)

Example:
https://www.ncbi.nlm.nih.gov/nuccore/827409863/

We are using this scrapy tutorial to get us started: [https://docs.scrapy.org/en/latest/intro/tutorial.html](https://docs.scrapy.org/en/latest/intro/tutorial.html)

