## Google Sheets

Initial doc for planning what to buy for the lab:
https://docs.google.com/spreadsheets/d/15Zq9YF15BgaULsAEMTxt-KhYwsmoW4YTU3X_HqN_CNI/edit?usp=sharing

Current inventory and items on order doc:
https://docs.google.com/spreadsheets/d/14k8RZ6WfAm7ok0fYLOaNPk9Iovx0UH8wcM-c8Npx_g4/edit?usp=sharing

Amanda M's W24 DNA Extraction and Lib Prep Schedule:
https://docs.google.com/spreadsheets/d/1i1opjABjKlnYr8vLKli01mFg2Rp386hwG71BKtpY2mk/edit?usp=sharing


## Google Drive

QUBS Data, including Qubit data on completed extractions, barcode layout file, and plating information:
https://drive.google.com/drive/folders/1UG6Tm5cR1D7DZi73ogAXsmaZZZDOschE?usp=sharing

## Amanda M's thoughts on organization for the Peromyscus project

All metadata for the Permyscus samples are kept in the PEROMYSCUS_DNA_AM Excel sheet that was initially sent to us by Vincent Careau from UOttawa (who gave us the mouse samples from QUBS). 

After extracting DNA from each sample and measuring it on the Qubit, I pulled the Qubit data from the machine onto a USB key, added in each sample's DNA numbers, then uploaded the file to the Google Drive, in the Qubit_Data folder. I then copied the concentration data into the PEROMYSCUS_DNA_AM Excel sheet, and also added the date of extraction, the name of the person who did the extraction, and any notes. 

For library prep, I added which library the sample is in, which restriction/ligation and PCR plate the sample is on and what well it's in, and which barcode plate was used. Each R/L plate should be drawn in the lab book prior to plating, so that there's a paper copy that can be looked at while in the lab, in addition to the excel file. 

After sequencing data is received and it's time to demultiplex the samples, a barcode key will need to be created that contains the sample number (which will become the name of the fasta file for the ind), and the barcode. This can be generated using the barcode plate and well position from the metadata file and the barcodes and well position from annealed_barcode_layout_march2024.csv file, in the Google Drive. 

When I choose which barcode plate to use for which R/L plate, I typically try to go in order i.e. R/L plate 1 = Barcode plate 1. This wasn't possible initially as we started R/L for library 1 before receiving all the barcode stock plates from Liz Mandeville. But as a rule, I do odd numbered R/L plates with odd numbered barcode plates, so that it's easier to intuitively know what goes with what and prevent mix ups. Following this rule for the remainder of library 1, the two partial plates 5 & 7 should go with barcode plate 3, and the full R/L plate 6 should go with barcode plate 4. 
