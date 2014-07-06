## The metrics
   1. [contig metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#contig-metrics)
   2. [read mapping metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#read-mapping-metrics)
   3. [comparative metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#comparative-metrics)
   4. [total assembly score](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#total-assembly-score)

### Contig metrics

Contig metrics are measures based entirely on analysing the set of contigs themselves.

These are informative, but are only weakly useful for judging assembly quality. For most of these metrics, we don't know what the optimum is, although we can recognise extremely bad values. For example, an extremely small (\<10,000) or extremely large (\>100,000) number of contigs is biologically implausible for most organisms, and therefore suggests a problem with the assembly.

These metrics should therefore be used only as a quick, crude way of detecting major problems with the assembly.

Transrate will output a set of contig metrics that looks like this:

```
Contig metrics:
-----------------------------------
n seqs                       147600
smallest                         83
largest                        8133
n bases                    69200630
mean len                     447.77
n under 200                   23838
n over 1k                     12804
n over 10k                        0
n with orf                    24771
mean orf percent              64.33
n90                             276
n70                             441
n50                             670
n30                            1021
n10                            1878
gc                             0.44
gc skew                        -0.0
at skew                        0.01
cpg ratio                      0.56
bases n                      178748
proportion n                    0.0
linguistic complexity           0.1
Contig metrics done in 148.810971135 seconds
```

| name          | explanation  |
| ------------- |:-------------|
| n_seqs | the number of contigs in the assembly |
| smallest | the size of the smallest contig |
| largest | the size of the largest contig |
| n_bases | the number of bases included in the assembly |
| mean_len | the mean length of the contigs |
| n > 1k | the number of contigs greater than 1,000 bases long |
| n > 10k | the number of contigs greater than 10,000 bases long |
| n with orf | the number of contigs that had an open reading frame |
| mean orf percent | the mean percent of the contig covered by an ORF |
| nX | the largest contig size at which at least X% of bases are contained in contigs at least this length |
| gc | % of bases that are G or C |
| gc skew | http://en.wikipedia.org/wiki/GC_skew |
| at skew | see GC skew |
| cpg ratio | count of CpG sites relative to expected number |
| bases n | the number of bases that are N |
| proportion n | the proportion of bases that are N |
| linguistic complexity | the total [linguistic complexity](http://en.wikipedia.org/wiki/Linguistic_sequence_complexity) of the assembly |

### Read mapping metrics

Read mapping metrics are based on aligning a subset of the reads used in the assembly to the assembled contigs. These are a way of determining how well the assembly is supported by the original experimental evidence, and can be very useful overall quality metrics. However, they should not be considered alone, as read mapping metrics can be high for very fragmented assemblies.

These metrics can be useful for optimising your assembly. In particular, we want to maximise the proportion of the read pairs that map to the contigs successfully and in a biologically plausible way.

| name          | explanation  | optimum
| ------------- |:-------------| :----
| total | the total number and proportion of reads pairs mapping | theoretically 100%, but with erroneous and contaminating reads, often closer to 95%
| good | the number and proportion of read pairs mapping in a way indicative of good assembly | as above
| bad | the number and proportion of reads pairs mapping in a way indicative of bad assembly | 0%
| unexpressed contigs | the number and proportion of contigs that **are not** supported by read evidence | 0%
| expressed contigs | the number and proportion of contigs that **are** supported by read evidence | 100%

'Good' pairs are those aligned in a biologically plausible way, i.e.:

- where both members are aligned
- in the correct orientation
- either on the same contig or... 
- within a plausible distance of the ends of two separate contigs.

Conversely, 'bad' pairs are those where one of the conditions for being 'good' are not met.

Additionally, the software calculates whether there is any evidence in the read mappings that different contigs originate from the same transcript. These theoretical links are called bridges, and the number of bridges is shown in the **supported bridges** metric. A low count of supported bridges could be good or bad depending on the context. If you have a fragmented assembly, a large number of supported bridges means that scaffolding could greatly improve it. On the other hand, a large number of supported bridges in an otherwise seemingly good assembly could be indicative of misassemblies.

The list of supported bridges is output to a file, `supported_bridges.csv`, in case you want to make use of the information. At a later date, transrate will include the ability to scaffold the assembly using this and other information.

### Comparative metrics

Comparative metrics involve comparing the assembly to a related reference species. These metrics are very powerful because they are an external validation of the experimental results.

Usually, the closer the reference species is to the species you've assembled, the more resolution you will have in your comparative metrics. In other words, there are likely to be more genes shared between closely related species than between distantly related species. This means that you are more likely to be able to distinguish between two assemblies of similar quality by using a closely related reference.

Taken with the read mapping metrics, comparative metrics allow you to optimise the quality of your assembly.

| name          | explanation  | optimum
| ------------- |:-------------|:----
| reciprocal hits | the number of reciprocal best hits against the reference using ublast. A high score indicates that a large number of real transcripts have been assembled. | As high as possible. The theoretical maximum is the number of contigs (**n_seqs**). In practise, the maximum depends on the evolutionary divergence between the assembled species and the reference.
| contig hit rate | the proportion of contigs having a reciprocal best hit | As high as possible (see above)
| reference hit rate | the proportion of reference sequences having a reciprocal best hit | As high as possible (see above)
| ortholog hit ratio | the mean ratio of alignment length to reference sequence length. A low score on this metric indicates the assembly contains full-length transcripts. |  Close to 1
| collapse factor | the mean number of reference proteins mapping to each contig. A high score on this metric indicates the assembly contains chimeras. |  Dependent on the phylogenomic relationship between the organisms, e.g. whether a genome duplication has taken place.

### Total assembly score

A total assembly score is calculated from the metrics. It takes into account:

- the **proportion of the read pairs that map in a biologically plausible way** ('good')
- the **proportion of the reference sequences having reciprocal best hits** ('rhr')
- the **mean ratio of alignment length to references sequence length** ('ohr')

The score is produced by taking the euclidean distance from the point [0, 0] of the assembly score described by the formula:

 (**good**, **rhr** \* **ohr**)