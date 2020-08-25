

M: Mandatory, O: Optional If an optional fields is not used, the value
NA must be used unless otherwise specified

CFF fields
----------

1\. **chr1** (M): Head gene chromosome, without the \"chr\" prefix. Must
contain only numbers 0-9 or X/Y

2\. **pos1:** (M): Head gene breakpoint. Gene start/end can also be used
if caller provides this instead of breakpoint

3\. **strand1** (O): head gene strand

4\. **chr2:** (M): tail gene chromosome

5\. **pos2** (M): tail gene breakpoint. Gene start/end can also be used
if caller provides this instead of breakpoint

6\. **strand2** (O): tail gene strand

7\. **library** (O): Can take on one of these values: NA/DNA/RNA

8\. **sample_name** (M): Name of the sample

9\. **sample_type** (O): Can take on one of these values:
NA/Tumor/Normal

10\. **disease**: Name of diesase (e.g. BRCA )

11\. **tool**: fusion caller name (e.g. defuse, fusionmap, etc). If
deFuse is the caller, the exact string \"defuse\" must be used (and not,
for example \"deFuse\"),

12\. **split_cnt** (O): Junction-crossing reads. If not provided, use
the value \"-1\".

13\. **span_cnt**(O): Reads mates which flank (span) the breakpoint. If
not provided, use the value \"-1\".

14\. **t_gene1** (M): Head gene. Can be an HGNC symbol, or a known alias

15\. **t_area1** (O): Intron, 5\'utr, 3\'utr, exon, etc (optional)

16\. **t_gene2** (M): tail gene

17\. **t_area2** (O): same as t_area1

**Notes**:\


CFF example
-----------

    chr1  pos1    strand1 chr2    pos2    strand2 library sample_name sample_type disease tool    split_cnt   span_cnt    t_gene1 t_area1 t_gene2 t_area2
    chr20   57227142        +       chr20   55929087        +       RNA     BT474   Tumor   VALIDATION      star_seqr       30      0       STX16   NA      RAE1    NA
    chr20   57227194        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      star_seqr       33      0       STX16-NPEPL1    NA      RAE1    NA
    chr20   57234690        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      star_seqr       36      1       STX16-NPEPL1    NA      RAE1    NA
    chr20   57234690        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      arriba  0       36      STX16   NA      RAE1    NA
    chr20   57227194        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      arriba  0       0       STX16   NA      RAE1    NA
    chr20   57227143        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      defuse  10      3       STX16   coding  RAE1    utr5p
    chr20   57227143        +       chr20   55929088        +       RNA     BT474   Tumor   VALIDATION      integrate       4       24      STX16   NA      MIR5095 NA

Cluster file
------------

In the merge step, the CFF entries are converted to cluster format

    cluster_type    gene1   gene2   max_split_cnt   max_span_cnt    sample_type     disease tools   inferred_fusion_type    gene1_on_bnd    gene1_close_to_bnd      gene2_on_bnd    gene2_close_to_bnd      dna_supp        samples chr1    breakpoint_1    chr2    breakpoint_2    captured_reads_tumor_mean       captured_reads_normal_mean      fusion_IDs
    TEST    STX16-NPEPL1,STX16      RAE1,MIR5095    36      36      Tumor   VALIDATION      integrate,arriba,defuse,star_seqr       CodingFusion    True    True    True    True    -9      BT474   chr20   57227143,57234690,57227142,57227194     chr20   55929087,55929088       -1.0    -1      F00000827,F00000050,F00000049,F00000922,F00000212,F00000051,F00000211

Cluster file (reduced fields)
-----------------------------

    gene1   gene2   chr1    breakpoint_1    chr2    breakpoint_2    max_split_cnt   max_span_cnt    sample_type disease tools   inferred_fusion_type    samples fusion_IDs
    STX16-NPEPL1,STX16  RAE1,MIR5095    chr20   57227143,57234690,57227142,57227194 chr20   55929087,55929088   36  36  Tumor   VALIDATION  integrate,arriba,defuse,star_seqr   CodingFusion    BT474   F00000827,F00000050,F00000049,F00000922,F00000212,F00000051,F00000211

Cluster fields (reduced)
------------------------

**gene1** Head gene.

**gene2** Tail gene

**chr1** Head gene chromosome

**breakpoint_1** Comma-separated list of breakpoints

**chr2** Tail gene chromosome

**breakpoint_2** Comma-separated list of breakpoints

**max_split_cnt** junction crossing reads (maximum value among all
callers)

**max_span_cnt** junction flanking reads (maximum value among all
callers)

**sample_type** (Tumor/Normal)

**disease**

**tools** Comma-separated list of fusion caller names

**inferred_fusion_type** Category assigned

**samples** Comma-separated list

**cancer_db_hits** Database hits extracted from FusionAnnotator output
(has value NA if FusionAnnotator not used)

**fusion_IDs** Comma-separated list of unique fusion identifiers which
correspond to separate calls in the annotated CFF file


