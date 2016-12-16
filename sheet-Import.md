## sheet _Import_ 
Assists the import of alignments in FASTA format, offering the possibility to select a defined region. 
#### Sequence input:
- Edit the file name and path to the alignment to be imported. Alternatively click the "_SetFASTA file_" button to open a windows dialog.
- Set Import parameters: 
 + **From**: import nucleotides into each sequence only beginning from this position of the alignment 
 + **To**: and only to this position. Set to 0 to import until the end. Ignore all other nucleotides
 + **Max Seq Length:** import no more than this nucleotides (prevent Excel to freeze trying to load to many data) 
- click in **Load**. The sequences will be imported from the file and replace the old sequences in all the worksheet. The number of sequences imported is shown in **Found**: while the number of nucloieotides imported from each sequence is shown in the **Imported nt** column.
- Select a name for each of the classification column appropriate to your project (Specie, Group, Genotype, Lineage, etc.). Classify each sequence for with you have that information, or keep in blank if not. Please be consistent - this classification will be used to apply filters to select the active group of sequences to be visualize and analyze.

