Welcome to the human-genome-notes wiki!

#Do over: Chose sin3b
``grep -e SIN3B metadata.tsv | wc -l``
#Output: 44
``grep -e SIN3B metadata.tsv | grep -e fastq | wc -l``
#Output: 4
``grep -e SIN3B metadata.tsv | grep -e fastq > sin3bfastq.txt``
``awk -F "\t" '{print $1}' sin3bfastq.txt | head``
# the "\t" is a delineator of the input file. In this case its /t because it's tab delineated
``awk -F "\t" '{print $1}' sin3bfastq.txt | head``
#Output: 
#ENCFF526SSV
#ENCFF953OIR
#ENCFF044ZTQ
#ENCFF119GEQ
``awk -F "\t" '{print $1, $4, $31, $37, $41, $43, $47}' sin3bfastq.txt | head``
# shows only the columns that we chose
``awk -F "\t" 'BEGIN{OFS="\t"}{print $1, $4, $31, $37, $41, $43, $47}' sin3bfastq.txt > select_columns_sin3bfastq.txt``
# makes a new file with only the columns we chose
# the output file is now tab delineated
# made a select columns file without headers in case problems arise later with calling data
awk -F "\t" 'BEGIN{OFS="\t"}{print $6}' select_columns_sin3bfastq.txt > url_only_sin3bfastq.txt
#make URL only output file 
#no headers incase that causes problems later 
#OFT sets output as tab delineated
 awk -F "\t" 'BEGIN{print "file_accession\texperiment_accession\tbio_replicate\tpaired_with\tmd5sum\turl\tcontrolled_by" }{OFS="\t"}{print $1,$4,$31,$37,$41,$43,$47}' sin3bfastq.txt > header_select_columns_sin3bfastq.txt
#for some reason you have to put OFS between header and column print otherwise it adds it every other line
awk -F " " '{print $6}' header_select_columns_sin3bfastq.txt > header_url_only_sin3bfastq.txt
#made a file with only the URLs containing a 'url' column header
# " " is because the file input was space delineated, no idea why
	
