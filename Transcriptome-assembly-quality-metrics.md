There is little consensus on how transcriptomes should be assessed for quality. Typically papers either use extremely basic contig metrics (e.g. number of contigs), genome assembly metrics (e.g N50 - not even a good genome metric!), or, more promisingly, metrics that compare the assembly to a related reference.

Transrate attempts to raise the bar for transcriptome assembly by implementing a full suite of metrics that should be informative for most organisms and biological questions.

### Principles of transrate

There are some basic principles that guide transrate.

#### what a transcriptome assembly is

- an assembly is a model of the set of transcripts from a (set of) biological sample(s) at a fixed point in time
- the sequenced reads are the direct experimental evidence we have for what the set of transcripts was, and therefore how good our model (transcriptome) is
- previous experiments in molecular biology give us evidence about what transcripts look like, and we can use our understanding of evolution combined with this evidence to gain insight into the quality of our model (transcriptome assembly)

#### what it means to have a 'good' assembly

It is important to realise that:

1. researchers perform transcriptome assembly with one or more biological questions in mind
2. regardless of the biological question, there is an absolute truth about what the real set of transcripts was

A transcriptome assembly that perfectly models the real set of transcripts will also be optimal for answering all biological questions. But that situation is unfortunately not realistic with current technology.

That leaves us with a choice: we could optimise for a transcriptome model that best matches the absolute truth, or we could optimise for one that best allows us to answer the biological question at hand. The choice affects which metrics are important, and is affected by what we want the transcriptome for.

In general, if you are generating a transcriptome for a single experiment to answer a single question and you are unlikely to use the transcriptome again for anything afterwards, you should optimise for the question at hand.

However, in most cases, a research group will perform transcriptome sequencing and assembly for a specific experiment - say, differential expression between two conditions - but the assembly will be useful for a multitude of other things afterwards. The fact that an assembly is a model of the set of transcripts makes it a suitable dataset for asking all sorts of questions (e.g. about transcript expression, sequence, structure, or evolution). In these cases, you should optimise for the best reconstruction of the true transcriptome.

## The metrics
   1. [contig metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#contig-metrics)
   2. [read mapping metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#read-mapping-metrics)
   3. [comparative metrics](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#comparative-metrics)
   4. [total assembly score](https://github.com/Blahah/transrate/wiki/Transcriptome-assembly-quality-metrics#total-assembly-score)

### Contig metrics

Contig metrics are measures based entirely on analysing the set of contigs themselves. At the moment, these are all related to the distribution of contig lengths and base content.

These are informative, but are only weakly useful for judging assembly quality. For most of these metrics, we don't know what the optimum is, although we can recognise extremely bad values. For example, an extremely small (\<1,000) or extremely large (\>500,000) number of contigs is biologically implausible for most organisms, and therefore suggests a problem with the assembly.

These metrics should therefore be used only as a quick, crude way of detecting major problems with the assembly.

| name          | explanation  |
| ------------- |:-------------|
| n_seqs | the number of contigs in the assembly |
| smallest | the size of the smallest contig |
| largest | the size of the largest contig |
| n_bases | the number of bases included in the assembly |
| mean_len | the mean length of the contigs |
| n > 1k | the number of contigs greater than 1,000 bases long |
| n > 10k | the number of contigs greater than 10,000 bases long |
| nX | the largest contig size at which at least X% of bases are contained in contigs at least this length |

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