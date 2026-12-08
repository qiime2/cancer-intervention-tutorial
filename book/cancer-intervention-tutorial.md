(cancer-intervention-tutorial)=
# Cancer Intervention Tutorial

:::{note} Recently updated
This tutorial was converted from its original version and substantially updated in December 2026.
We're interested in any feedback you have, including anything that's unclear, out of date, or not working as described.
Please share it on the tutorial's [issue tracker](https://github.com/qiime2/cancer-intervention-tutorial/issues).
:::

::::{margin}
:::{admonition} Videos and slides
- [Introduction to the QIIME 2 Cancer Microbiome Intervention video tutorial](https://www.youtube.com/watch?v=iqz1c2QhUD8&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [An introduction to QIIME 2](https://www.youtube.com/watch?v=XIyZWpfcZ6U&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Semantic types and data formats in QIIME 2](https://www.youtube.com/watch?v=PUsvtJgpNtE&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Introduction to the Cancer Microbiome Intervention Tutorial data](https://www.youtube.com/watch?v=mvJH5a85tZ0&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Sharing your analysis results with collaborators using QIIME 2 View](https://www.youtube.com/watch?v=63c5ZevDrLs)
- [Workshop slides](https://docs.google.com/presentation/d/1lg6nH-M-Myr5KoYRDYDYDTuhl4YMs8_6yQ0xLcx0Shc/edit?usp=sharing)
:::
::::

The Cancer Intervention Tutorial (CIT) was originally developed for the 2022 NIH Foundation for Advanced Education in the Sciences Microbiome Bioinformatics with QIIME 2 workshop, taught online January 31 - February 4, 2022.
It was subsequently released with [corresponding video content](https://youtube.com/playlist?list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt) on the [QIIME 2 YouTube channel](https://youtube.com/qiime2).
The written content here has continued to evolve with our evolving understanding of best practices for data analysis, and presents use of the latest version of [QIIME 2](https://qiime2.org).
The videos have not been regenerated, and therefore present the most recent version of [QIIME 2](xref:rachis-glossary-target#term-qiime-2) at the time of their recording, which was 2022.2.
This means that for some content, the video and written content may have diverged.
We generally recommend use of the latest version of QIIME 2 as we're constantly working to improve it, so the written content here should take precedence over the video content.
But, you'll find that in general there have not been a lot of [breaking changes](xref:rachis-glossary-target#term-breaking-change) so the commands still align quite well between the two.

This tutorial is intended to be read like a book, from beginning to end.

This tutorial assumes two things:
 * First, that you've read [Getting Started with QIIME 2](https://docs.qiime2.org/en/stable/explanations/getting-started/).
   This will help you understand some of the informatics-y jargon used here.
   Also, see [the project glossary](https://news.rachis.org/en/latest/glossary/) for help with our jargon.
 * And second, that you have a working installation of QIIME 2 (learn how to install QIIME 2 at https://install.qiime2.org).
   If you'd rather not install QIIME 2 before reading this document, all outputs that will be generated are linked from this document - so, the QIIME 2 installation is optional, but the tutorial is written assuming that you're running each command (including any in the Exercises) as they are presented.

(cit-study-background)=
:::::{dropdown} The data used in this tutorial

### Hematopoietic cell transplantation data

This tutorial focuses on data reused from [Liao et al (2021) _Compilation of longitudinal microbiota data and hospitalome from hematopoietic cell transplantation patients_](https://www.nature.com/articles/s41597-021-00860-8) ({cite:t}`liao-data-2021`).

We thank the study participants for the contribution of their valuable samples while undergoing cancer treatment, and we thank {cite:t}`liao-data-2021` for their considerable efforts to make these data accessible to the cancer microbiome research community.

Any work that uses these data should cite {cite:t}`liao-data-2021` **and** the original studies (which are all cited in {cite:t}`liao-data-2021`).
Our analyses will primarily focus on the samples collected for [_Reconstitution of the gut microbiota of antibiotic-treated patients by autologous fecal microbiota transplant_](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6468978/) ({cite:t}`taur-autofmt-2018`).

#### Structure of the tutorial

:::{admonition} Jargon: feature table, feature data
:class: jargon
If terms like *feature table* and *feature data* aren't clear right now, the [gut-to-soil tutorial](xref:gut-to-soil-target#gut-to-soil-16s-tutorial) may be a better initial entry point as those terms are defined there and illustrated with simplified figures.
:::

This tutorial is split into two parts:

1. **The upstream tutorial** covers steps up to the generation of the feature table, which tallys the frequency of amplicon sequence variants (ASV) on a per-sample basis, and feature data which lists the sequence that defines each ASV in the feature table.
2. **The downstream tutorial** begins with a feature table and feature data and constitutes the analysis and interpretation of that information.
   We'll spend the majority of the week on the **downstream** tutorial.

The two parts of this tutorial are both derived from the same data set {cite:t}`liao-data-2021`.
The **upstream** tutorial uses a relatively small number of samples (n=41) and is designed to allow us to work through the most computationally expensive steps of the analysis quickly, so you can get experience running these steps.
By working with fewer samples, these steps can be run in just a few minutes.

The **downstream** tutorial uses the complete feature table and feature data published in FigShare by {cite:t}`liao-data-2021`.
Since that data set contains many more samples (n=12,546) and over 550,000,000 sequences, it would be very time-consuming to run the **upstream** steps on this data interactively.
We will show how to load that data in QIIME 2, and do some filtering of the full data to focus our work on specific samples of interest.
In our case, we'll work with the {cite:t}`taur-autofmt-2018` samples.
However, the full dataset will be available for you to filter in other ways, and to experiment with on your own.
As the authors note: _These microbiota data, combined with the curated clinical metadata presented here, can serve as powerful hypothesis generators for microbiome studies._

:::::

(cit-recommended-readings)=
::::{dropdown} Recommended readings

The following readings will provide background information for this tutorial.
These are presented in priority order.

1. [_Reconstitution of the gut microbiota of antibiotic-treated patients by autologous fecal microbiota transplant_](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6468978/) ({cite:t}`taur-autofmt-2018`)
1. [_Compilation of longitudinal microbiota data and hospitalome from hematopoietic cell transplantation patients_](https://www.nature.com/articles/s41597-021-00860-8) ({cite:t}`liao-data-2021`)
1. [Getting started with QIIME 2](https://docs.qiime2.org/en/stable/explanations/getting-started/)
1. [_q2-longitudinal: Longitudinal and Paired-Sample Analyses of Microbiome Data_](http://dx.doi.org/10.1128/mSystems.00219-18) ({cite:t}`bokulich-q2long-2018`)

::::

(cit-upstream)=
## Upstream tutorial

(cit-metadata)=
### Exploring the tutorial metadata

::::{margin}
:::{admonition} Videos
- [Sample Metadata](https://www.youtube.com/watch?v=hh6pqmzJWds&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Exploring the tutorial metadata](https://www.youtube.com/watch?v=4CIOUr9fNDs&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

#### Access the study metadata

Here we'll begin our work with QIIME 2 and the tutorial data.
We'll start by downloading the [metadata](xref:rachis-glossary-target#term-metadata), generating a summary of it, and exploring that summary.

First, download the metadata.

:::{describe-usage}
:scope: cancer-intervention
def partial_metadata_factory():
    ## This function is identical to the filter.md metadata_factory function - should
    ## be able to call that once issue#1 is addressed.
    import tempfile
    import requests
    import pandas as pd
    import numpy as np

    import qiime2

    sample_metadata_url = 'https://data.qiime2.org/2024.5/tutorials/liao/sample-metadata.tsv'
    data = requests.get(sample_metadata_url)
    with tempfile.NamedTemporaryFile() as f:
        f.write(data.content)
        sample_metadata = pd.read_csv(f.name, index_col='SampleID', sep='\t')
    patient_sample_counts = sample_metadata['PatientID'].value_counts()
    sample_metadata['patient-sample-counts'] = \
        patient_sample_counts[sample_metadata['PatientID']].values


    transplant_metadata_url = 'https://data.qiime2.org/2024.5/tutorials/liao/transplant-metadata.tsv'
    data = requests.get(transplant_metadata_url)
    with tempfile.NamedTemporaryFile() as f:
        f.write(data.content)
        transplant_metadata = pd.read_csv(f.name, sep='\t')
    # If a patient received multiple HCTs, keep data only on the most recent.
    # This is useful for simplifying downstream workflows.
    transplant_metadata = transplant_metadata.sort_values('TimepointOfTransplant')
    most_recent_transplant_metadata = transplant_metadata.drop_duplicates(subset=['PatientID'], keep='last')
    most_recent_transplant_metadata = most_recent_transplant_metadata.set_index('PatientID')


    autoFmtControlIds = {'C%d' % i for i in range(1,12)}
    autoFmtTreatmentIds = {'T%d' % i for i in range(1,15)}
    new_column = {}
    for ptid, aptid in most_recent_transplant_metadata['autoFmtPatientId'].items():
        if aptid in autoFmtControlIds:
            value = 'control'
        elif aptid in autoFmtTreatmentIds:
            value = 'treatment'
        else:
            value = np.nan
        new_column[ptid] = value
    most_recent_transplant_metadata['autoFmtGroup'] = pd.Series(new_column)

    sample_metadata = sample_metadata.join(most_recent_transplant_metadata, on='PatientID')

    sample_metadata['categorical-time-relative-to-hct'] = \
        pd.cut(sample_metadata['DayRelativeToNearestHCT'],
               [-1000, -1, 5, 1000],
               labels=['pre', 'peri', 'post'])

    sample_metadata['week-relative-to-hct'] = \
        pd.cut(sample_metadata['DayRelativeToNearestHCT'],
               [-1000, -14, -7, 0, 7, 14, 21, 28, 35, 42, 1000],
               labels=[-3, -2, -1, 0, 1, 2, 3, 4, 5, 6])

    sample_metadata = sample_metadata.astype(
            {'categorical-time-relative-to-hct': object,
             'week-relative-to-hct': float})

    return qiime2.Metadata(sample_metadata)

def fmt_metadata_factory():
    # obtain the metadata that we've been using so far
    sample_metadata = partial_metadata_factory().to_dataframe()

    # obtain the autoFMT-specific metadata
    import tempfile
    import requests
    import pandas as pd
    import numpy as np

    import qiime2

    fmt_metadata_url = 'https://data.qiime2.org/2024.5/tutorials/liao/fmt-metadata.tsv'
    data = requests.get(fmt_metadata_url)
    with tempfile.NamedTemporaryFile() as f:
        f.write(data.content)
        f.flush()
        fmt_metadata = pd.read_csv(f.name, sep='\t')
    fmt_metadata = fmt_metadata.set_index('PatientID')

    # join the two metadata collections, dropping duplicate columns
    sample_metadata = sample_metadata.join(fmt_metadata.drop(['autoFmtPatientId'], axis=1), on='PatientID')

    # Create new column relating all samples to day relative to FMT treatment.
    # For patients in the "control" group, this will be the day they were
    # assigned to that group, which is when they would have received the FMT
    # (or one to two days before that) if they had been assigned to the
    # "treatment" group.
    fmt_day = sample_metadata['FMTDayRelativeToNearestHCT'].fillna(
                sample_metadata['RandomizationDayRelativeToNearestHCT'])
    day_relative_to_fmt = sample_metadata['DayRelativeToNearestHCT'] - fmt_day
    sample_metadata.insert(0, 'day-relative-to-fmt', day_relative_to_fmt, True)

    sample_metadata['week-relative-to-fmt'] = \
        pd.cut(sample_metadata['day-relative-to-fmt'],
               [-1000, -14, -7, 0, 7, 14, 21, 28, 35, 42, 1000],
               labels=[-3, -2, -1, 0, 1, 2, 3, 4, 5, 6])

    sample_metadata['categorical-time-relative-to-fmt'] = \
        pd.cut(sample_metadata['day-relative-to-fmt'],
               [-1000, -1, 5, 1000],
               labels=['pre', 'peri', 'post'])

    sample_metadata = sample_metadata.astype(
            {'categorical-time-relative-to-fmt': object,
             'week-relative-to-fmt': float})

    return qiime2.Metadata(sample_metadata)

sample_metadata = use.init_metadata('sample_metadata', fmt_metadata_factory)
:::

#### View the metadata

Next, we'll get a view of the study metadata as QIIME 2 sees it.
This will allow you to assess whether the metadata that QIIME 2 is using is as you expect.
You can do this using the `tabulate` [action](xref:rachis-glossary-target#term-action) in QIIME 2's `q2-metadata` [plugin](xref:rachis-glossary-target#term-plugin) as follows.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='metadata', action_id='tabulate'),
    use.UsageInputs(input=sample_metadata),
    use.UsageOutputNames(visualization='metadata_summ_1')
)
:::

(cit-importing)=
### Importing demultiplexed sequence data

::::{margin}
:::{admonition} Videos
- [Importing and demultiplexing](https://www.youtube.com/watch?v=QMqKd7HGBbQ&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [16S Lab protocols](https://www.youtube.com/watch?v=Om8hzI9QZTQ&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Importing demultiplexed sequence data](https://www.youtube.com/watch?v=ZE4Ey-YmK2s&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

In this section of the tutorial, we'll [import](xref:rachis-glossary-target#term-import) raw fastq data that is already demultiplexed (i.e., separated into per-sample fastq files) into a QIIME 2 [artifact](xref:rachis-glossary-target#term-artifact).

:::{tip}
The sequence data imported here are in the Casava 1.8 demultiplexed format, which is one of several forms that demultiplexed sequence data can be delivered in.
For importing your own demultiplexed paired-end data, we generally recommend a fastq manifest file, which maps each [sample identifier](xref:rachis-glossary-target#term-sample-identifier) to the file paths of its forward and reverse reads.
You can ask your sequencing center to provide a fastq manifest file for your sequencing data, which should be easy for them to generate based on the [file specification](https://docs.qiime2.org/en/latest/how-to-guides/how-to-import/#import-fastq-manifest); if they're not able to do this, you can use a tool like [fq-manifestor](https://forum.qiime2.org/t/fq-manifestor-a-web-app-for-generating-fastq-manifest-files/34114) to generate one.
:::

#### Importing

We'll begin with the data import.

:::{describe-usage}
def casava_directory_factory():
    import tempfile
    import requests
    import shutil

    import qiime2
    from q2_types.per_sample_sequences import \
        CasavaOneEightSingleLanePerSampleDirFmt

    sequence_data_url = 'https://data.qiime2.org/2024.5/tutorials/liao/fastq-casava.zip'
    data = requests.get(sequence_data_url)
    with tempfile.NamedTemporaryFile(mode='w+b') as f:
        f.write(data.content)
        f.flush()

        dir_fmt = CasavaOneEightSingleLanePerSampleDirFmt()
        shutil.unpack_archive(f.name, str(dir_fmt), 'zip')

    return dir_fmt

data_to_import = use.init_format('data_to_import', casava_directory_factory)
:::

:::{describe-usage}
from q2_types.per_sample_sequences import \
    CasavaOneEightSingleLanePerSampleDirFmt

demultiplexed_sequences = use.import_from_format(
    'demultiplexed_sequences',
    semantic_type='SampleData[PairedEndSequencesWithQuality]',
    variable=data_to_import,
    view_type=CasavaOneEightSingleLanePerSampleDirFmt)
:::

#### Generating and viewing a summary of the imported data

After the import is complete, you can generate a summary of the imported artifact.
This summary contains several important pieces of information.

First, it tells you how many sequences were obtained for each of the samples.
The  expected number of sequences per sample will vary depending on the sequencing technology that was applied and the the number of samples that were multiplexed in your run.
You should review this, and ensure that you are getting the expected number of sequences on average.

Second, this summary provides interactive figures that illustrate sequence quality.
This will give you an overview of the quality of your sequencing run, and you'll need to extract information from these plots to perform quality control on the data in the next step of the tutorial.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='demux', action_id='summarize'),
    use.UsageInputs(data=demultiplexed_sequences),
    use.UsageOutputNames(visualization='demultiplexed_sequences_summ'),
)
:::

(cit-denoising)=
### Denoising sequence data with DADA2

::::{margin}
:::{admonition} Videos
- [Denoising](https://www.youtube.com/watch?v=PmtqSa4Z1TQ&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Denoising sequence data with DADA2](https://www.youtube.com/watch?v=181bMy9YB9I&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

#### Performing sequence quality control (i.e., denoising)

Next, we'll perform quality control or denoising of the sequence data with DADA2 {cite:t}`callahan-dada2-2016`, which is accessible through the q2-dada2 plugin.
Since our reads are paired end, we'll use the `denoise_paired` action in the q2-dada2 plugin.
This performs quality filtering, chimera checking, and paired- end read joining.

The `denoise_paired` action requires a few parameters that you'll set based on the sequence quality score plots that you previously generated in the summary of the demultiplex reads.
You should review those plots and identify where the quality begins to decrease, and use that information to set the `trunc_len_*` parameters.
You'll set that for both the forward and reverse reads using the `trunc_len_f` and `trunc_len_r` parameters, respectively.
If you notice a region of lower quality in the beginning of the forward and/or reverse reads, you can optionally trim bases from the beginning of the reads using the `trim_left_f` and `trim_left_r` parameters for the forward and reverse reads, respectively.

Spend a couple of minutes reviewing the quality score plots and think about where you might want to truncate the forward and reverse reads, and if you'd like to trim any bases from the beginnings.

::::{margin}
:::{admonition} Greg's guidance on choosing these values

I typically try to apply some objective criteria when selecting these values.
For example, in reviewing the quality score plots, I noticed that the twenty-fifth percentile quality score drops below 30 at position 204 in the forward reads and 205 in the reverse reads.
I chose to use those values for the required truncation lengths.

Since the first base of the reverse reads is slightly lower than those that follow, I choose to trim that first base in the reverse reads, but apply no trimming to the forward reads.
This trimming is probably unnecessary here, but is useful here for illustrating how this works.
:::
::::

:::{describe-usage}
asv_sequences_0, feature_table_0, dada2_stats, base_transition_stats = use.action(
    use.UsageAction(plugin_id='dada2', action_id='denoise_paired'),
    use.UsageInputs(demultiplexed_seqs=demultiplexed_sequences,
                    trunc_len_f=204,
                    trim_left_r=1, trunc_len_r=205,),
    use.UsageOutputNames(representative_sequences='asv_sequences_0',
                        table='feature_table_0',
                        denoising_stats='dada2_stats',
                        base_transition_stats='base_transition_stats')
)
:::

#### Reviewing the DADA2 run statistics

The first output of DADA2 that we'll look at is the run statistics.
You can generate a viewable summary using the following command.
This file will tell you how many reads were filtered from each sample and why.

:::{describe-usage}
stats_as_md = use.view_as_metadata('stats_dada2_md', dada2_stats)

use.action(
    use.UsageAction(plugin_id='metadata', action_id='tabulate'),
    use.UsageInputs(input=stats_as_md),
    use.UsageOutputNames(visualization='dada2_stats_summ')
)
:::

#### Generating and reviewing summaries of the feature table and feature data

The next two outputs of DADA2 will form the basis of the majority of the microbiome analyses that you'll run, in connection with your [sample metadata](xref:rachis-glossary-target#term-sample-metadata).
This is the feature table and feature data.
The feature table describes which amplicon sequence variants (ASVs) were observed in which samples, and how many times each ASV was observed in each sample.
The feature data in this case is the sequence that defines each ASV.
Generate and explore the summaries of each of these files.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=feature_table_0, metadata=sample_metadata),
    use.UsageOutputNames(summary='feature_table_0_summ',
                         sample_frequencies='feature_table_0_sample_frequencies',
                         feature_frequencies='feature_table_0_feature_frequencies'),
)

use.action(
    use.UsageAction(plugin_id='feature_table', action_id='tabulate_seqs'),
    use.UsageInputs(data=asv_sequences_0),
    use.UsageOutputNames(visualization='asv_sequences_0_summ'),
)
:::

:::{note}
We've now reached the end of the **upstream** tutorial.
When we begin working on the **downstream** tutorial, we'll work with larger feature table and feature data artifacts representing many more samples.
The samples that we worked with in this tutorial are a small subset of what we'll work with in the **downstream** tutorial.
:::

(cit-downstream)=
## Downstream tutorial

(cit-filtering)=
### Filtering feature tables

::::{margin}
:::{admonition} Video
- [Filtering feature tables](https://www.youtube.com/watch?v=2eZ8_ThLTkw&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

We'll next obtain a much larger feature table representing all of the samples included in the ({cite}`liao-data-2021`) dataset.
These would take too much time to denoise for a tutorial, so we'll start with the feature table, sequences, and metadata provided by the authors and filter to samples that we'll use for our analyses.
If you'd like to perform other experiments with this feature table, you can do that using the full feature table or a subset that you define by filtering.

#### Access the data

First, download the full feature table.

:::{describe-usage}
feature_table_url = 'https://data.qiime2.org/2024.5/tutorials/liao/full-feature-table.qza'

def artifact_from_url(url):
    def factory():
        import tempfile
        import requests
        import qiime2

        data = requests.get(url)

        with tempfile.NamedTemporaryFile() as f:
            f.write(data.content)
            f.flush()
            result = qiime2.Artifact.load(f.name)

        return result
    return factory

feature_table = use.init_artifact(
        'feature-table',
        artifact_from_url(feature_table_url))
:::

Next, download the ASV sequences.

:::{describe-usage}
seqs_url = 'https://data.qiime2.org/2024.5/tutorials/liao/rep-seqs.qza'

feature_sequences = use.init_artifact(
    'rep-seqs',
    artifact_from_url(seqs_url))
:::

#### View the metadata

We'll take a quick look at the QIIME 2-formatted study metadata to refresh our memories.
Either review the summary that you previously generated, or generate another one.

::::{admonition} Expand this box for help generating a metadata summary.
:class: dropdown

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='metadata', action_id='tabulate'),
    use.UsageInputs(input=sample_metadata),
    use.UsageOutputNames(visualization='metadata_summ')
)
:::
::::

#### Generate summaries of full table and sequence data

Next, it's useful to generate summaries of the feature table and sequence data.
We did this after running DADA2 previously, but since we're now working with a new feature table and new sequence data, we should look at a summary of this table as well.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=feature_table, metadata=sample_metadata),
    use.UsageOutputNames(summary='table',
                         sample_frequencies='table_sample_frequencies',
                         feature_frequencies='table_feature_frequencies'),
)

use.action(
    use.UsageAction(plugin_id='feature_table', action_id='tabulate_seqs'),
    use.UsageInputs(data=feature_sequences),
    use.UsageOutputNames(visualization='rep_seqs_summ'),
)
:::

:::{exercise}
:label: q1

Which column or columns in the metadata could be used to identify samples that were included in the autoFMT study?
:::

:::{solution} q1
:class: dropdown

Several columns contain this information, such as autoFmtGroup which contains the value "treatment" if the subject was in the treatment group, "control" if the subject was in the control group, and no value if the patient was not enrolled in this particular study.
:::

#### Filter the feature table to the autoFMT study samples

In this tutorial, we're going to work specifically with samples that were included in the autoFMT randomized trial.
We'll now begin a series of filtering steps applied to both the feature table and the sequences to select only features and samples that are relevant to that study.

First, we'll remove samples that are not part of the autoFMT study from the feature table.
We identify these samples using the metadata.
Specifically, this step filters samples that do not contain a value in the autoFmtGroup column in the metadata.

We do this with the `where` parameter, which selects the samples to keep by their values in the sample metadata, much like a search query (here, `autoFmtGroup IS NOT NULL`).
This is a [where clause](xref:rachis-glossary-target#term-where-clause), and the same syntax lets you select samples by a range of values, as we'll do in the next filtering step, or by a list of categories.

:::{describe-usage}
autofmt_table, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_samples'),
    use.UsageInputs(table=feature_table, metadata=sample_metadata,
                    where="autoFmtGroup IS NOT NULL"),
    use.UsageOutputNames(filtered_table='autofmt_table')
)
:::

We can now summarize the feature table again to observe how it changed as a result of this first filtering step.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=autofmt_table, metadata=sample_metadata),
    use.UsageOutputNames(summary='autofmt_table_summ',
                         sample_frequencies='autofmt_table_sample_frequencies',
                         feature_frequencies='autofmt_table_feature_frequencies'),
)
:::

:::{exercise}
:label: q2

How many samples and features are in this feature table after filtering?
How does that compare to the feature table prior to filtering?
:::

:::{solution} q2
:class: dropdown

Aftering filtering there are 556 samples and 4,256 features represented in the feature table.

Prior to filtering to just the autoFMT study, there were 12,546 samples and 17,865 features represented in the feature table.
:::

#### Perform additional filtering steps on feature table

Before we proceed with the analysis, we'll apply a few more filtering steps.

First, we're going to focus in on a specific window of time - mainly the ten days prior to the patients cell transplant through seventy days following the transplant.
Some of the subjects in this study have very long-term microbiota data, but since many don't it helps to just focus our analysis on the temporal range that is most relevant to this analysis.

:::{describe-usage}
filtered_table_1, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_samples'),
    use.UsageInputs(table=autofmt_table, metadata=sample_metadata,
                    where="DayRelativeToNearestHCT BETWEEN -10 AND 70"),
    use.UsageOutputNames(filtered_table='filtered_table_1')
)
:::

Finally, we'll filter features from the feature table if they don't occur in at least two samples.
This filter is used here primarily to reduce the runtime of some of the downstream steps for the purpose of this tutorial.
This filter isn't necessary to run in your own analyses.

:::{describe-usage}
filtered_table_2, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_features'),
    use.UsageInputs(table=filtered_table_1, min_samples=2),
    use.UsageOutputNames(filtered_table='filtered_table_2')
    )
:::

:::{exercise}
:label: q3

Generate a summary of this latest filtered feature table on your own (expand this box for help if necessary).
How many samples and features are in this feature table?
:::

::::{solution} q3
:class: dropdown

:::{describe-usage}
_, _, filtered_table_2_feature_frequencies = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=filtered_table_2, metadata=sample_metadata),
    use.UsageOutputNames(summary='filtered_table_2_summ',
                         sample_frequencies='filtered_table_2_sample_frequencies',
                         feature_frequencies='filtered_table_2_feature_frequencies'),
)
:::

The final feature table resulting from this series of steps contains 406 samples and 2,458 features.
Approximately 23,000,000 sequences are represented in this feature table.

Be sure to run this command, as we'll use one of its outputs when we summarize the taxonomic annotations.
::::

#### Filter features from sequence data to reduce runtime of feature annotation

At this point, we have filtered features from our feature table, but those features are still present in our sequence data.
In the next section we'll be performing some computationally expensive operations on these sequences, so to make those go quicker we'll next filter all features that are no longer in our feature table from our collection of feature sequences.

:::{describe-usage}
filtered_sequences_1, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_seqs'),
    use.UsageInputs(data=feature_sequences, table=filtered_table_2),
    use.UsageOutputNames(filtered_data='filtered_sequences_1')
    )
:::

(cit-taxonomy)=
### Taxonomic annotation of observed sequences

::::{margin}
:::{admonition} Videos
- [Taxonomic assignment](https://www.youtube.com/watch?v=Z9w2VZHJMZs&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Taxonomic annotation of observed sequences](https://www.youtube.com/watch?v=4atlTl1A4Kc&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

In this section we'll perform annotation of the features that were observed in this study by performing taxonomic classification of the sequences.
This allows us to assess what organisms are represented by the ASV sequences that we observed in this study.

#### Taxonomic labeling of ASVs

We'll start with taxonomic annotation of our ASV sequences.
The classifier used here is trained on reference sequences and taxonomy from GTDB version 202.0, which is an old version of the GTDB reference database [@10.1093/nar/gkab776].
We use it here because the reference data is relatively small, enabling classifier training and application to run on most modern computers.
For comparison, GTDB version 202.0 contains 32,884 sequences (31,319 Bacteria + 1,565 Archaea) while GTDB version 232.0 (the most recent version, as of this writing on 8 December 2026) contains 93,770 sequences (88,481 Bacteria + 5,289 Archaea).

Training a taxonomy classifier can be a slow and memory-intensive step, and this is one of the slower steps in this tutorial.

First, we'll obtain the sequence data and the associated taxonomy annotations.
This is done using the [RESCRIPt plugin](xref:rachis-library-target#q2-plugin-rescript) {cite:p}`robeson-rescript-2021`, which provides many utilities that are useful for training taxonomy classifiers.
Here we'll use the [`get-gtdb-data` action](xref:rachis-library-target#q2-action-rescript-get-gtdb-data), which automates the downloading of reference data from the GTDB database.
We'll apply it here to download the 16S reference from GTDB version 202.0, including both the `FeatureData[Sequence]` and `FeatureData[Taxonomy]` artifacts.

:::{describe-usage}
reference_taxonomy, reference_sequences = use.action(
    use.UsageAction(plugin_id='rescript',
                    action_id='get_gtdb_data'),
    use.UsageInputs(version='202.0',
                    db_type='SpeciesReps',
                    db_url='australia'),
    use.UsageOutputNames(gtdb_taxonomy='reference-taxonomy',
                         gtdb_sequences='reference-sequences'))
:::

We'll next use this reference data to train a Naïve Bayes taxonomy classifier.
Note that in the following command we change two parameters, `feat-ext--n-features` and `classify--chunk-size`, from their default settings during training here to allow the classifier to be trained with less memory.
We don't recommend changing these from their defaults in practice.[^classifier-training-defaults]
Rather this change is made here because this is a tutorial: we want users to be able to quickly follow along on their personal computer, where in practice classifier training on the most up-to-date rRNA reference databases often requires the use of a high-performance computer (HPC), like a university cluster computer.
To remind readers that they shouldn't use this classifier in practice, we're going to refer to the one we build here as our *suboptimal 16S rRNA classifier*.

:::{describe-usage}
classifier, = use.action(
    use.UsageAction(plugin_id='feature_classifier',
                    action_id='fit_classifier_naive_bayes'),
    use.UsageInputs(reference_reads=reference_sequences,
                    reference_taxonomy=reference_taxonomy,
                    feat_ext__n_features=2048,
                    classify__chunk_size=2000),
    use.UsageOutputNames(classifier='suboptimal-16S-rRNA-classifier'))
:::

When you're ready to work on your own data, one of the choices you'll need to make is what classifier to use for your data.
You can discover pre-trained classifiers, including classifiers for the most recent versions of GTDB and SILVA, on the [rachis-library](https://library.rachis.org).
If you don't find a classifier that will work for you there, you may be able to [find one on the Forum](https://forum.qiime2.org/tag/taxonomy) or you can [train your own](https://github.com/bokulich-lab/RESCRIPt).
If you do plan to train your own, we recommend the use of environment-weighted classifiers {cite:p}`kaehler-clawback-2019`, also available from the [rachis-library](https://library.rachis.org).

Next, use that classifier to assign taxonomic labels to the ASV sequences.

:::{describe-usage}
taxonomy, = use.action(
    use.UsageAction(plugin_id='feature_classifier', action_id='classify_sklearn'),
    use.UsageInputs(classifier=classifier, reads=filtered_sequences_1),
    use.UsageOutputNames(classification='taxonomy'),
)
:::

Finally, generate a human-readable summary of the taxonomic annotations.
We'll do this by adding them to a `tabulate-seqs` summary of our sequences, like the one we generated for the full sequence data, together with each feature's frequency and the number of samples it was observed in, which come from the feature table summary in the solution to [](#q3) (so be sure you've run that command).
In this command, we provide a label for the `taxonomy.qza` input, which labels the reference database in the resulting [visualization](xref:rachis-glossary-target#term-visualization)'s column header.
This is possible because this input is defined as a [Collection](xref:rachis-glossary-target#term-collection), so we could provide multiple `FeatureData[Taxonomy]` artifacts as input to this step (for example, to compare taxonomic annotations obtained with different classifiers).

:::{describe-usage}
filtered_table_2_feature_frequencies_md = use.view_as_metadata(
    'filtered_table_2_feature_frequencies_md',
    filtered_table_2_feature_frequencies)

taxonomy_collection = use.construct_artifact_collection(
    'taxonomy_collection', {'GTDB_r202_SpeciesReps': taxonomy})

use.action(
    use.UsageAction(plugin_id='feature_table', action_id='tabulate_seqs'),
    use.UsageInputs(data=filtered_sequences_1,
                    taxonomy=taxonomy_collection,
                    metadata=filtered_table_2_feature_frequencies_md),
    use.UsageOutputNames(visualization='filtered_sequences_1_summ'),
)
:::

#### Filtering features based on their taxonomy

::::{margin}
:::{note}
If you need to filter human genome reads from your sequence data, for example before depositing sequences into a public repository, you should use a filter that specifically detects and removes human reads.
This can be achieved in QIIME 2 using the [`q2-quality-control` plugin's `filter-reads-human-pangenome` action](xref:rachis-library-target#q2-action-quality-control-filter-reads-human-pangenome).
:::

:::{tip}
Depending on the reference taxonomy that you're using, it may be useful to apply filters excluding other labels.
For example, filtering `Eukaryota` is a good idea if you're sequencing 16S data and annotating your sequences with the Silva database (since eukaryotes contain the 18S rather than 16S variant of the small subunit rRNA, you shouldn't expect to observe them in a 16S survey).
It can also be useful to filter uninformative taxonomic assignments, such as `Unassigned` and `Unclassified`.
:::
::::

Taxonomic annotations provide useful information that can also be used in quality filtering of our data.
A common step in 16S analysis is to remove sequences from an analysis that aren't assigned to a phylum.
In a human microbiome study such as this, these may for example represent reads of human genome sequence that were unintentionally sequences.

This filtering can be applied as follows by providing the feature table and the taxonomic annotations that were just created.
The `include` parameter here specifies that an annotation must contain the text `p__`, which in the GTDB taxonomy is the prefix for all phylum-level taxonomy assignments.
Taxonomic labels that don't contain `p__` therefore were maximally assigned to the domain (i.e., kingdom) level.
If you're interested in filtering `Chloroplast` or `Mitochondria` (i.e., organelle 16S sequences) from your data, see [this QIIME 2 Forum post](https://forum.qiime2.org/t/using-multiple-taxonomy-classifiers-for-comparison-or-in-filtering-workflows/34349).

:::{describe-usage}
filtered_table_3, = use.action(
    use.UsageAction(plugin_id='taxa', action_id='filter_table'),
    use.UsageInputs(table=filtered_table_2, taxonomy=taxonomy, mode='contains',
                    include=['p__']),
    use.UsageOutputNames(filtered_table='filtered_table_3')
)
:::

#### Filtering samples with low sequence counts

::::{margin}
:::{note}
The threshold of 10,000 sequences applied here is not strongly evidence-based.
Rather it's applied based on reviewing summaries of the feature tables that have been generated to this point, and selecting a value that retains most of the samples.
We'll explore this threshold in more detail, including assessing whether 10,000 sequences leads to stable summaries of the microbiome samples used in this tutorial, later in the tutorial.
:::
::::

You may have noticed when looking at feature table summaries earlier that some of the samples contained very few ASV sequences.
These often represent samples which didn't amplify or sequence well, and when we start visualizing our data low numbers of sequences can cause misleading results, because the observed composition of the sample may not be reflective of the sample's actual composition.
For this reason it can be helpful to exclude samples with low ASV sequence counts from our samples.
Here, we'll filter out samples from which we have obtained fewer than 10,000 sequences.

:::{describe-usage}
filtered_table_4, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_samples'),
    use.UsageInputs(table=filtered_table_3, min_frequency=10000),
    use.UsageOutputNames(filtered_table='filtered_table_4')
    )
:::

::::{margin}
:::{tip}
You can often find helpful tips for your analyses on the QIIME 2 Forum.
For example, [this forum post](https://forum.qiime2.org/t/phylogenetic-tree-effect-on-downstream-analysis/19127) contains example commands for performing taxonomy-based filtering steps for removing features with uninformative or unexpected taxonomic assignments.
Be sure to make use of the (free!)
[QIIME 2 Forum](https://forum.qiime2.org) - there are loads of valuable information there that can help you improve your analysis.
:::
::::

After filtering ASVs that were not assigned a phylum, and filtering samples with low ASV sequence counts, we can remove ASV sequences that are no longer represented in our table from the collection of ASV sequences by filtering to only the features that are contained in the feature table.
This step isn't required, but can help to speed up some downstream steps.

:::{describe-usage}
filtered_sequences_2, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_seqs'),
    use.UsageInputs(data=feature_sequences, table=filtered_table_4),
    use.UsageOutputNames(filtered_data='filtered_sequences_2')
    )
:::

:::{exercise}
:label: q4

Try summarizing the feature table that was created by this round of filtering.
Expand this box if you need help.
:::

::::{solution} q4
:class: dropdown

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=filtered_table_4, metadata=sample_metadata),
    use.UsageOutputNames(summary='filtered_table_4_summ_exercise',
                         sample_frequencies='filtered_table_4_exercise_sample_frequencies',
                         feature_frequencies='filtered_table_4_exercise_feature_frequencies'),
)
:::
::::

#### Generate taxonomic composition barplots

We'll now get one of our first views of our microbiome sample compositions using a taxonomic barplot.
This can be generated with the following command.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='taxa', action_id='barplot'),
    use.UsageInputs(table=filtered_table_4, taxonomy=taxonomy,
                    metadata=sample_metadata),
    use.UsageOutputNames(visualization='taxa_bar_plots_1'),
)
:::

(cit-phylogeny)=
### Phylogenetic tree construction

::::{margin}
:::{admonition} Videos
- [Phylogenetic reconstruction](https://www.youtube.com/watch?v=0nEabGxFxlY&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Phylogenetic tree construction](https://www.youtube.com/watch?v=_SlnhQRhpIE&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

In this section we'll continue our efforts to annotate the features we observed in this study, this time by building a phylogenetic tree from the sequences.

We'll use the tree to compute phylogenetic diversity metrics, such as Faith's Phylogenetic Diversity and UniFrac, which take into account how closely related the features in our samples are to one another, rather than treating all features as equally distinct.
These are relatedness-based diversity metrics, which the [gut-to-soil tutorial](xref:gut-to-soil-target#gut-to-soil-16s-tutorial) introduces together with the other categories of diversity metrics in its [alpha and beta diversity background](https://gut-to-soil-tutorial.readthedocs.io/en/latest/gut-to-soil-16s-tutorial/#alpha-and-beta-diversity-analysis-background).
If you're new to microbiome analysis with QIIME 2, we recommend starting with the gut-to-soil tutorial, which covers these and other topics in more depth than this tutorial does.

QIIME 2 offers a few ways to build phylogenetic trees, including *de novo* (i.e., reference-free) approaches in the [q2-phylogeny plugin](xref:rachis-library-target#q2-plugin-phylogeny) and a reference-based approach in the [q2-fragment-insertion plugin](xref:rachis-library-target#q2-plugin-fragment-insertion) [@10.1128/mSystems.00021-18], which we'll use here.
The reference-based approach inserts the observed sequences into a pre-computed reference tree.
It is generally considered to result in a higher-quality tree than *de novo* tree building, but you need to have a reference tree that you trust, and by default it is specific to 16S rRNA marker gene analysis.
Both approaches are illustrated in [*How to infer phylogenies with `q2-phylogeny` and `q2-fragment-insertion`*](https://docs.qiime2.org/en/latest/how-to-guides/infer-phylogenies/).

#### Inserting sequences into a reference phylogenetic tree

First, download the reference database for fragment insertion, which contains a reference tree built from the Greengenes 13_8 99% OTU sequences and the alignment of those sequences.

:::{describe-usage}
sepp_refs_gg_13_8 = use.init_artifact_from_url(
    'sepp_refs_gg_13_8',
    'https://data.qiime2.org/classifiers/sepp-ref-dbs/sepp-refs-gg-13-8.qza')
:::

Next, insert our ASV sequences into the reference tree with the [`sepp` action](xref:rachis-library-target#q2-action-fragment-insertion-sepp), which aligns each sequence to the reference alignment and then places it in the reference tree.
This is one of the slowest steps in this tutorial.
The reference tree comes from Greengenes 13_8, while our taxonomic annotations came from GTDB; that's ok, because we use the tree only to measure how closely related our sequences are, not to name them, but in general it would be preferable to use the same reference artifacts for all steps.
([Later in this tutorial](#kmer-diversity-comparison) we'll discuss an alternative relatedness-based approach for computing diversity metrics, if you don't have a reference tree that you're happy with.)

:::{describe-usage}
sepp_tree, sepp_placements = use.action(
    use.UsageAction(plugin_id='fragment_insertion', action_id='sepp'),
    use.UsageInputs(representative_sequences=filtered_sequences_2,
                    reference_database=sepp_refs_gg_13_8),
    use.UsageOutputNames(tree='sepp_tree', placements='sepp_placements'),
)
:::

Finally, remove any features that couldn't be placed in the tree from the feature table with the [`filter-features` action](xref:rachis-library-target#q2-action-fragment-insertion-filter-features).
Phylogenetic diversity metrics need every feature in the feature table to be in the tree.
The features that this step removes are written to a separate table, so you can check what was lost (in our test runs of this tutorial, it removed none).

:::{describe-usage}
filtered_table_5, sepp_removed_table = use.action(
    use.UsageAction(plugin_id='fragment_insertion', action_id='filter_features'),
    use.UsageInputs(table=filtered_table_4, tree=sepp_tree),
    use.UsageOutputNames(filtered_table='filtered_table_5',
                         removed_table='sepp_removed_table'),
)
:::

(cit-even-sampling)=
### Identifying an even sampling depth for use in diversity metrics

::::{margin}
:::{admonition} Videos
- [Rarefaction](https://www.youtube.com/watch?v=g5BdGP4V5YA&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Identifying an even sampling depth](https://www.youtube.com/watch?v=W1W9jcrMFHs&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

As we begin performing more analyses of the samples in our feature table, an important parameter that needs to be defined is the even sampling (i.e. [rarefaction](xref:rachis-glossary-target#term-rarefaction)) depth that diversity metrics need to be computed at.
Because most diversity metrics are sensitive to different sampling depths across different samples, it is common to randomly subsample the counts from each sample to a specific value.
For example, if you define your sampling depth as 500 sequences per sample, the counts in each sample will be subsampled without replacement so that each sample in the resulting table has a total count of 500.
If the total count for any sample(s) are smaller than this value, those samples will be dropped from the downstream analyses.
Choosing this value is tricky.
We recommend making your choice by reviewing the information presented in the feature table summary file.
Choose a value that is as high as possible (so you retain more sequences per sample) while excluding as few samples as possible.

#### Generate a feature table summary

First, let's create and view a summary of the most recent feature table that was created.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='feature_table', action_id='summarize'),
    use.UsageInputs(table=filtered_table_4, metadata=sample_metadata),
    use.UsageOutputNames(summary='filtered_table_4_summ',
                         sample_frequencies='filtered_table_4_sample_frequencies',
                         feature_frequencies='filtered_table_4_feature_frequencies'),
)
:::

#### Alpha rarefaction plots

After choosing an [even sampling depth](xref:rachis-glossary-target#term-even-sampling-depth), it's also helpful to see if your diversity metrics appear to have stabilized at that depth of coverage.
You can do this for alpha diversity using an alpha rarefaction plot.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='diversity', action_id='alpha_rarefaction'),
    use.UsageInputs(table=filtered_table_4, metrics={'shannon'},
                    metadata=sample_metadata, max_depth=33000),
    use.UsageOutputNames(visualization='shannon_rarefaction_plot'))
:::

#### Beta rarefaction plots

Similarly, you can evaluate whether your beta diversity metrics appear stable at the depth you have selected.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='diversity', action_id='beta_rarefaction'),
    use.UsageInputs(table=filtered_table_4, metric='braycurtis',
                    clustering_method='nj', sampling_depth=10000,
                    metadata=sample_metadata),
    use.UsageOutputNames(visualization='braycurtis_rarefaction_plot'))
:::

(cit-core-metrics)=
### Computing diversity metrics

::::{margin}
:::{admonition} Video
- [Computing diversity metrics](https://www.youtube.com/watch?v=J5-70uyS-mw&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

Next we'll compute alpha and beta diversity metrics.
Alpha diversity metrics describe the diversity within each sample (for example, the number of features observed in it), and beta diversity metrics describe how different each pair of samples is.
We'll compute qualitative metrics, which consider only whether each feature is present in a sample, and quantitative metrics, which also consider each feature's abundance.
We'll also compute both identity-based metrics, which treat all features as equally distinct, and relatedness-based (here, phylogenetic) metrics, which use the tree that we just built.
The gut-to-soil tutorial's [alpha and beta diversity background](https://gut-to-soil-tutorial.readthedocs.io/en/latest/gut-to-soil-16s-tutorial/#alpha-and-beta-diversity-analysis-background) presents these categories, and illustrates the metrics that we'll compute here.

Because diversity metrics are sensitive to differences in [sequencing depth](xref:rachis-glossary-target#term-sequencing-depth) across samples, we compute them on feature tables in which every sample has been evenly sampled to the same depth (the even sampling depth discussed in the previous section).
Resampling the table once (rarefying) makes the results depend on that one random subsample, and leaves out much of the data that was sequenced.
We'll instead use rarefaction: the [q2-boots plugin](xref:rachis-library-target#q2-plugin-boots) [@10.12688/f1000research.156295.1] rarefies the feature table `n` times, computes each diversity metric on each of the rarefied tables, and then averages the `n` results for each metric (by default, using the median alpha diversity value of each sample and the medoid distance matrix).
The gut-to-soil tutorial discusses rarefying and rarefaction in more detail in its [section on even sampling](https://gut-to-soil-tutorial.readthedocs.io/en/latest/gut-to-soil-16s-tutorial/#even-sampling), and choosing a sampling depth in its section on [selecting an even sampling depth](xref:gut-to-soil-target#gut-to-soil-tutorial:selecting-an-even-sampling-depth).

#### Rarefaction-based diversity metrics

`core-metrics` requires your feature table, your rooted phylogenetic tree, and your sample metadata as input.
It additionally requires that you provide the sampling depth that this analysis will be performed at.
Determining what value to provide for this parameter is often one of the most confusing steps of an analysis for users, and we therefore have devoted time to discussing this in the videos and in the previous section.
In the interest of retaining as many of the samples as possible, we'll set our sampling depth to 10,000 for this analysis.

We'll also set `n`, the number of times the feature table is rarefied, to 3, and sample without replacement (`replacement=False`), which is what makes this rarefaction rather than bootstrapping.
We use `n=3` here only to keep this tutorial's run time and the size of its results small.
In practice we recommend `n=100` or `n=1000`, keeping in mind that run time increases linearly with `n`.

:::{describe-usage}
core_metrics_results = use.action(
    use.UsageAction(plugin_id='boots', action_id='core_metrics'),
    use.UsageInputs(table=filtered_table_5, phylogeny=sepp_tree,
                    metadata=sample_metadata, sampling_depth=10000,
                    n=3, replacement=False),
    use.UsageOutputNames(resampled_tables='resampled_tables',
                         alpha_diversities='alpha_diversities',
                         distance_matrices='distance_matrices',
                         pcoas='pcoas',
                         emperor_plots='emperor_plots',
                         scatter_plot='core_metrics_scatter_plot'),
)
:::

:::{describe-usage}
observed_features_vector = use.get_artifact_collection_member(
    'observed_features_vector', core_metrics_results.alpha_diversities,
    'observed_features')
faith_pd_vector = use.get_artifact_collection_member(
    'faith_pd_vector', core_metrics_results.alpha_diversities, 'faith_pd')
shannon_vector = use.get_artifact_collection_member(
    'shannon_vector', core_metrics_results.alpha_diversities, 'shannon')
evenness_vector = use.get_artifact_collection_member(
    'evenness_vector', core_metrics_results.alpha_diversities, 'pielou_e')
unweighted_unifrac_distance_matrix = use.get_artifact_collection_member(
    'unweighted_unifrac_distance_matrix',
    core_metrics_results.distance_matrices, 'unweighted_unifrac')
weighted_unifrac_distance_matrix = use.get_artifact_collection_member(
    'weighted_unifrac_distance_matrix',
    core_metrics_results.distance_matrices, 'weighted_unifrac')
:::

As you can see, this command generates many outputs including both QIIME 2 artifacts and visualizations.
Most of the outputs are data that we'll subsequently explore, but you can take a look at the visualizations that are generated now.
There is a single scatterplot generated which contains all alpha and beta diversity metric values, with beta diversity distance matrices having been passed through PCoA ordination.

Open `core-metrics-scatter-plot.qzv`.
Its *xField* and *yField* drop-downs list the first three PCoA axes of each beta diversity metric (each labeled with the percentage of the variation in the distances that it explains), each alpha diversity metric, and the numeric columns of the sample metadata, and its *colorBy* drop-down lists the metadata columns that you can color the samples by.

:::{exercise}
:label: cit-compare-beta-metrics

Compare the beta diversity metrics with one another by plotting one metric's PCoA axis against another's.
For example, plot unweighted UniFrac Axis 1 against Jaccard Axis 1 (both qualitative metrics), and weighted UniFrac Axis 1 against Bray-Curtis Axis 1 and then against Bray-Curtis Axis 2 (all quantitative metrics).
If two axes capture the same pattern in the data, the samples will fall close to a line (the sign of a PCoA axis is arbitrary, so the line can slope either way).
Which metrics agree most closely?

Then plot unweighted UniFrac Axis 1 against `faith_pd`.
What do you notice?
:::

:::{solution} cit-compare-beta-metrics
:class: dropdown

Unweighted UniFrac Axis 1 and Jaccard Axis 1 agree very closely (in our test run of this tutorial, their Spearman correlation was 0.93): both are qualitative metrics, and their main axes capture the same pattern.
The quantitative metrics agree less closely, and the pattern that one of them shows on its first axis can appear on another axis of a different metric: weighted UniFrac Axis 1 was more closely related to Bray-Curtis Axis 2 (0.78) than to Bray-Curtis Axis 1.

Unweighted UniFrac Axis 1 is also very closely related to Faith's Phylogenetic Diversity (-0.92 in our test run): the main difference between these samples in unweighted UniFrac is how much phylogenetic diversity they contain.
:::

Next, add time to the plot.
Plot `week-relative-to-hct` on the x-axis and unweighted UniFrac Axis 1 on the y-axis, and color the samples by `autoFmtGroup`.
Then do the same with `week-relative-to-fmt` on the x-axis.

:::{exercise}
:label: cit-pcoa-over-time

How do the samples move along unweighted UniFrac Axis 1 in the weeks before and after the transplant (HCT)?
Is there a similar pattern in the weeks before and after the FMT?
:::

:::{solution} cit-pcoa-over-time
:class: dropdown

The samples collected before the HCT (weeks -2 and -1) lie toward one end of unweighted UniFrac Axis 1, and in the first three weeks after the HCT the samples move toward the other end, in both the control and the treatment groups.
Because this axis is closely related to Faith's Phylogenetic Diversity (see [](#cit-compare-beta-metrics)), this suggests a loss of phylogenetic diversity following the transplant.
In our test run, the treatment group's samples had moved further back toward their pre-transplant positions by weeks 5 and 6 than the control group's had, but a plot like this can't tell us whether that difference is meaningful; in the next section, we'll use a statistical model to test a related question about alpha diversity.

Plotted against `week-relative-to-fmt`, there's no clear pattern: the HCT, rather than the FMT, appears to be the main event in these samples' time courses, but more investigation is needed here.
When tracking microbiomes across time in different subjects, it's important to integrate information on which subject each sample is derived from to identify patterns and avoid violating assumptions of independence in statistical tests.
The [q2-FMT plugin](https://library.rachis.org/plugins/qiime2/q2-fmt) [@10.1371/journal.pcbi.1013299] is designed specifically for tracking microbiome engraftment following FMT, and the [q2-longitudinal plugin](xref:rachis-library-target#q2-plugin-longitudinal) {cite:p}`bokulich-q2long-2018`, which we'll use here shortly, helps us track change over time on a per-subject basis.
:::

(kmer-diversity-comparison)=
::::{admonition} How does phylogenetic diversity compare to other relatedness-based diversity assessments?
:class: dropdown

Phylogenetic trees aren't the only way to integrate the relatedness of features in diversity metrics.
The [q2-kmerizer plugin](xref:rachis-library-target#q2-plugin-kmerizer) [@10.1128/msystems.01550-24] instead decomposes each ASV sequence into its constituent length-k words, or kmers, and uses those kmers as the features of the table, each counted as many times as the ASVs that contain it were observed.
Sequences that are more closely related share more kmers, so diversity metrics computed on this kmer table integrate the relatedness of the features.

These approaches achieve the same goal in different ways: phylogenetic relationships are inferred from the data using a series of models (here, for aligning our sequences to a reference and placing them in a reference tree), while kmer-based relatedness is a directly measured property of the sequences, with a single free parameter, k.
The phylogenetic tree, when correct, carries more information, but each step carries assumptions and errors can propagate forward into the diversity metrics.
In practice, kmer-based diversity metrics appear to perform no worse than phylogeny-based ones [@10.1128/msystems.01550-24].
The gut-to-soil tutorial uses the kmer-based approach for its diversity analysis, and [describes it in more detail](xref:gut-to-soil-target#gut-to-soil:kmer-based-diversity-analysis).

Here we'll compute kmer-based diversity metrics with the q2-boots plugin's [`kmer-diversity` pipeline](xref:rachis-library-target#q2-action-boots-kmer-diversity), using the same feature table, sampling depth and number of iterations as `core-metrics` above.
As there, we use `n=3` only to keep the tutorial's run time and the size of its results small, and we recommend `n=100` or `n=1000` in practice.

:::{describe-usage}
kmer_diversity_results = use.action(
    use.UsageAction(plugin_id='boots', action_id='kmer_diversity'),
    use.UsageInputs(table=filtered_table_5, sequences=filtered_sequences_2,
                    metadata=sample_metadata, sampling_depth=10000,
                    n=3, replacement=False),
    use.UsageOutputNames(resampled_tables='kmer_resampled_tables',
                         kmer_tables='kmer_tables',
                         alpha_diversities='kmer_alpha_diversities',
                         distance_matrices='kmer_distance_matrices',
                         pcoas='kmer_pcoas',
                         scatter_plot='kmer_diversity_scatter_plot'),
)
:::

Open `kmer-diversity-scatter-plot.qzv` and compare it with the `core-metrics` scatter plot that you explored above.
For example, plot kmer Jaccard Axis 1 against Axis 2 in this plot and unweighted UniFrac Axis 1 against Axis 2 in the other, coloring the samples by the same metadata column in both, and then do the same with kmer Bray-Curtis and weighted UniFrac.
(This plot's Jaccard and Bray-Curtis axes were computed from the kmer table, so they differ from the Jaccard and Bray-Curtis axes in the `core-metrics` scatter plot, which were computed from the ASV table.)
Do the samples have similar arrangements in the two plots?

Comparing ordination plots by eye is subjective, so next we'll quantify how similar the kmer-based and phylogenetic distance matrices are with Mantel tests.
A Mantel test computes the correlation between the distances in two distance matrices computed for the same samples, and tests whether that correlation is stronger than expected by chance by repeatedly permuting the samples in one of the matrices.
We'll compare kmer Jaccard distances with unweighted UniFrac distances (both qualitative metrics), and kmer Bray-Curtis distances with weighted UniFrac distances (both quantitative metrics).
We took the UniFrac distance matrices out of the `core-metrics` results earlier, so first we'll take the kmer distance matrices out of the `kmer-diversity` results.

:::{describe-usage}
kmer_jaccard_distance_matrix = use.get_artifact_collection_member(
    'kmer_jaccard_distance_matrix',
    kmer_diversity_results.distance_matrices, 'jaccard')
kmer_braycurtis_distance_matrix = use.get_artifact_collection_member(
    'kmer_braycurtis_distance_matrix',
    kmer_diversity_results.distance_matrices, 'braycurtis')
:::

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='diversity', action_id='mantel'),
    use.UsageInputs(dm1=unweighted_unifrac_distance_matrix,
                    dm2=kmer_jaccard_distance_matrix,
                    label1='unweighted UniFrac', label2='kmer Jaccard'),
    use.UsageOutputNames(visualization='mantel_unweighted_unifrac_kmer_jaccard'),
)

use.action(
    use.UsageAction(plugin_id='diversity', action_id='mantel'),
    use.UsageInputs(dm1=weighted_unifrac_distance_matrix,
                    dm2=kmer_braycurtis_distance_matrix,
                    label1='weighted UniFrac', label2='kmer Bray-Curtis'),
    use.UsageOutputNames(visualization='mantel_weighted_unifrac_kmer_braycurtis'),
)
:::

:::{exercise}
:label: cit-mantel-tests

Open the two Mantel test results.
Are the kmer-based and phylogenetic distance matrices significantly correlated?
How strong are the correlations?
:::

:::{solution} cit-mantel-tests
:class: dropdown

Yes: both tests have a p-value of 0.001, the smallest p-value possible with 999 permutations, and both correlations are strong (in our test run of this tutorial, Spearman's rho was 0.85 for both pairs of metrics).
The kmer-based and phylogenetic metrics therefore describe very similar relationships among these samples.
With hundreds of samples, a Mantel test can find even a weak correlation significant, so here the strength of the correlation (rho) is more informative than the p-value.
:::
::::

(cit-alpha-diversity)=
### Alpha diversity visualizations

::::{margin}
:::{admonition} Videos
- [Alpha diversity metrics](https://www.youtube.com/watch?v=tucm8y5xi88&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Alpha diversity visualizations](https://www.youtube.com/watch?v=NIGbYdGErLw&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

#### Alpha group significance

First we'll look for general patterns, by comparing different categorical groupings of samples to see if there is some relationship to richness.

To start with, we'll examine 'observed features':
:::{describe-usage}

use.action(
    use.UsageAction('diversity', 'alpha_group_significance'),
    use.UsageInputs(
        alpha_diversity=observed_features_vector,
        metadata=sample_metadata),
    use.UsageOutputNames(visualization='alpha_group_sig_obs_feats')
)
:::

The first thing to notice is the high variability in each individual's richness (`PatientID`).
The centers and spreads of the individual distributions are likely to obscure other effects, so we will want to keep this in mind.
Additionally, we have repeated measures of each individual, so we are violating independence assumptions when looking at other categories.
(Kruskal-Wallis is a non-parameteric test, but like most tests, still requires samples to be independent.)

Keeping in mind that other categories are probably inconclusive, we notice that there are differences in stool consistency (solid vs non-solid).

Because these data were derived from a study in which participants received auto-fecal microbiota transplant, we may also be interested in whether there was a difference in richness between the control group and the auto-FMT group.

Looking at ``autoFmtGroup`` we see that there is no apparent difference, but we also know that we are violating independence with our repeated measures, and all patients received a bone-marrow transplant which may be a stronger effect.
(The goal of the auto-FMT was to mitigate the impact of the marrow transplant.)

We will use a more advanced statistical model to explore this question.


#### Linear Mixed Effects

In order to manage the repeated measures, we will use a linear mixed-effects model.
In a mixed-effects model, we combine fixed-effects (your typical linear regression coefficients) with random-effects.
These random effects are some (ostensibly random) per-group coefficient which minimizes the error within that group.
In our situation, we would want our random effect to be the `PatientID` as we can see each subject has a different baseline for richness (and we have multiple measures for each patient).
By making that a random effect, we can more accurately ascribe associations to the fixed effects as we treat each sample as a "draw" from a per-group distribution.

There are several ways to create a linear model with random effects, but we will be using a *random-intercept*, which allows for the per-subject intercept to take on a different average from the population intercept (modeling what we saw in the group-significance plot above).

::::{margin}
:::{note}
It is called a random effect because the cause of the per-subject deviation from the population intercept is not known.
Its source is "random" in the statistical sense.
That is randomness is not introduced to the model, but is instead tolerated by it.
Additionally, unlike fixed-effects, there are no particular meanings for the random-effect's estimates (and are therefore not reported).
After all, how would we ascribe any particular association to the unknown?
:::
::::

First let's evaluate the general trend of the transplant.

:::{describe-usage}

md_observed_features = use.view_as_metadata(
    'md_observed_features',
     observed_features_vector)

merged_observed_features = use.merge_metadata(
    'merged_observed_features',
    sample_metadata,
    md_observed_features)

use.action(
    use.UsageAction('longitudinal', 'linear_mixed_effects'),
    use.UsageInputs(metadata=merged_observed_features,
                    state_column='DayRelativeToNearestHCT',
                    individual_id_column='PatientID',
                    metric='observed_features'),
    use.UsageOutputNames(visualization='lme-obs-features-HCT')
)

:::

Here we see a significant association between richness and the bone marrow transplant.

We may also be interested in the effect of the auto fecal microbiota transplant.
It should be known that these are generally correlated, so choosing one model over the other will require external knowledge.


:::{describe-usage}
use.action(
    use.UsageAction('longitudinal', 'linear_mixed_effects'),
    use.UsageInputs(metadata=merged_observed_features,
                    state_column='day-relative-to-fmt',
                    individual_id_column='PatientID',
                    metric='observed_features'),
    use.UsageOutputNames(visualization='lme-obs-features-FMT')
)
:::

We also see a downward trend from the FMT.
Since the goal of the FMT was to ameliorate the impact of the bone marrow transplant protocol (which involves an extreme course of antibiotics) on gut health, and the timing of the FMT is related to the timing of the marrow transplant, we might deduce that the negative coefficient is primarily related to the bone marrow transplant procedure.
(We can't prove this with statistics alone however, in this case, we are using abductive reasoning).

Looking at the log-likelihood, we also note that the HCT result is slightly better than the FMT in accounting for the loss of richness.
But only slightly, if we were to perform model testing it may not prove significant.

In any case, we can ask a more targeted question to identify if the FMT was useful in recovering richness.

By adding the ``autoFmtGroup`` to our linear model, we can see if there are different slopes for the two groups, based on an *interaction term*.


:::{describe-usage}
use.action(
    use.UsageAction('longitudinal', 'linear_mixed_effects'),
    use.UsageInputs(metadata=merged_observed_features,
                    state_column='day-relative-to-fmt',
                    group_columns='autoFmtGroup',
                    individual_id_column='PatientID',
                    metric='observed_features'),
    use.UsageOutputNames(visualization='lme-obs-features-treatmentVScontrol')
)
:::

Here we see that the ``autoFmtGroup`` is not on its own a significant predictor of richness, but its interaction term with ``Q('day-relative-to-fmt')`` is.
This implies that there are different slopes between these groups, and we note that given the coding of ``Q('day-relative-to-fmt'):autoFmtGroup[T.treatment]`` we have a positive coefficient which counteracts (to a degree) the negative coefficient of ``Q('day-relative-to-fmt')``.

:::{warning}
The slopes of the regression scatterplot in this visualization are not the same fit as our mixed-effects model in the table.
They are a naive OLS fit to give a sense of the situation.
A proper visualization would be a partial regression plot which can condition on other terms to show some effect in "isolation".
This is not currently implemented in QIIME 2.
:::

:::{exercise}
:label: q5
How would you test the above models with a different diversity index, such as Faith's Phylogenetic Diversity?
:::

::::{solution} q5
:class: dropdown

**Group Significance:**
:::{describe-usage}
use.action(
    use.UsageAction('diversity', 'alpha_group_significance'),
    use.UsageInputs(
        alpha_diversity=faith_pd_vector,
        metadata=sample_metadata),
    use.UsageOutputNames(visualization='alpha_group_sig_faith_pd')
)
:::

**Linear-Mixed-Effects**:
:::{describe-usage}
md_faith_pd = use.view_as_metadata(
    'md_faith_pd',
     faith_pd_vector)

merged_faith_pd = use.merge_metadata(
    'merged_faith_pd',
    sample_metadata,
    md_faith_pd)

use.action(
    use.UsageAction('longitudinal', 'linear_mixed_effects'),
    use.UsageInputs(metadata=merged_faith_pd,
                    state_column='day-relative-to-fmt',
                    group_columns='autoFmtGroup',
                    individual_id_column='PatientID',
                    metric='faith_pd'),
    use.UsageOutputNames(visualization='lme_faith_pd_treatmentVScontrol')
)
:::
::::

(cit-beta-diversity)=
### Beta diversity visualizations

::::{margin}
:::{admonition} Videos
- [Beta diversity metrics](https://www.youtube.com/watch?v=7H_LhmGafOc&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Beta diversity visualizations](https://www.youtube.com/watch?v=rdGSK51iaIM&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

#### Integrating ordination values in taxonomy barplots

A useful feature of QIIME 2 is that many kinds of artifacts can be [viewed as metadata](https://use.rachis.org/en/latest/how-to-guides/artifacts-as-metadata/), which lets you integrate per-sample results in other visualizations.
For example, alpha diversity values such as Faith's Phylogenetic Diversity are computed on a per-sample basis, and thus can be viewed or used as QIIME 2 sample metadata.
Since beta diversity metrics such as UniFrac are computed on pairs of samples, they're not as useful to view or use as metadata.
However, ordination values computed from distance matrices, for example a sample's PCoA Axis 1 and Axis 2 values, are computed per sample and so can be viewed or used as metadata.

In the next few steps, we'll integrate our Faith PD, evenness, and Shannon diversity values, and the first three PCoA axes of our unweighted UniFrac distance matrix, as metadata in a taxonomy barplot.
The PCoA results from `core-metrics` contain one axis for each sample, so we'll first compute a PCoA of the unweighted UniFrac distance matrix with only three axes, which keeps the number of new metadata columns manageable.

:::{describe-usage}
faith_pd_as_metadata = use.view_as_metadata('faith_pd_as_metadata', faith_pd_vector)
evenness_as_metadata = use.view_as_metadata('evenness_as_metadata', evenness_vector)
shannon_as_metadata = use.view_as_metadata('shannon_as_metadata', shannon_vector)

unweighted_unifrac_pcoa, = use.action(
    use.UsageAction(plugin_id='diversity', action_id='pcoa'),
    use.UsageInputs(distance_matrix=unweighted_unifrac_distance_matrix,
                    number_of_dimensions=3),
    use.UsageOutputNames(pcoa='unweighted_unifrac_pcoa')
)
uu_pcoa_as_metadata = use.view_as_metadata('uu_pcoa_as_metadata',
                                           unweighted_unifrac_pcoa)


expanded_sample_metadata = use.merge_metadata('expanded_sample_metadata',
                                              sample_metadata,
                                              faith_pd_as_metadata,
                                              evenness_as_metadata,
                                              shannon_as_metadata,
                                              uu_pcoa_as_metadata)
:::

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='metadata', action_id='tabulate'),
    use.UsageInputs(input=expanded_sample_metadata),
    use.UsageOutputNames(visualization='expanded_metadata_summ')
)
:::

To see how this information can be used, let's generate another version of our taxonomy barplots that includes these new metadata values.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='taxa', action_id='barplot'),
    use.UsageInputs(table=filtered_table_4, taxonomy=taxonomy,
                    metadata=expanded_sample_metadata),
    use.UsageOutputNames(visualization='taxa_bar_plots_2'),
)
:::

::::{margin}
:::{tip}
QIIME 2's [q2-diversity](xref:rachis-library-target#q2-plugin-diversity) plugin provides visualizations for assessing whether microbiome composition [differs across groups of independent samples](xref:rachis-library-target#q2-action-diversity-beta-group-significance) (for example, individuals with a certain disease state and healthy controls) and for assessing whether [differences in microbiome composition are correlated with differences in a continuous variable](xref:rachis-library-target#q2-action-diversity-beta-correlation) (for example, subjects' body mass index).
These tools assume that all samples are independent of one another, and therefore aren't applicable to the data used in this tutorial where multiple samples are obtained from the same individual.
We therefore don't illustrate the use of these visualizations on this data.
:::
::::

Open `taxa-bar-plots-2.qzv`, set the taxonomic level to genus (Level 6), and sort the samples by `faith_pd`.
Then sort them by `Axis 1`, the first PCoA axis of unweighted UniFrac.

:::{exercise}
:label: cit-barplot-sorting

How does the taxonomic composition of the samples with the lowest Faith's Phylogenetic Diversity differ from that of the samples with the highest?
When sorting by unweighted UniFrac Axis 2 (remember that [Axis 1 is strongly associated with Faith's Phylogenetic Diversity](#cit-compare-beta-metrics)), what genera seem to dominate for the lowest PCoA Axis 2 values?
What genera dominate the highest PCoA values?
This is one way to explore the taxonomic differences that drive your ordination results.
:::

:::{solution} cit-barplot-sorting
:class: dropdown

Most of the samples with the lowest Faith's PD are dominated by a single taxon, most often a member of the Enterococcaceae (which our classifier didn't assign to a genus) or *Streptococcus*.

In our test runs of this tutorial, the samples with the lowest values on unweighted UniFrac Axis 2 were most often dominated by *Streptococcus*, followed by *Staphylococcus*, *Lactococcus*, and *Veillonella*.
The samples with the highest values were most often dominated by members of the Lachnospiraceae (*Blautia_A*, or Lachnospiraceae that our classifier didn't assign to a genus) or of the Enterococcaceae.
The sign of a PCoA axis is arbitrary, so in your run these groups of samples may be at opposite ends of the axis.
:::

(cit-longitudinal)=
### Longitudinal microbiome analysis

::::{margin}
:::{admonition} Videos
- [Longitudinal analyses](https://www.youtube.com/watch?v=K3gzz5DGTc0&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Longitudinal microbiome analysis](https://www.youtube.com/watch?v=cMRc2KiZZdk&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
- [Sample classification](https://www.youtube.com/watch?v=VA1LWZmg12E&list=PLbVDKwGpb3XmvnTrU40zHRT7NZWWVNUpt)
:::
::::

In this section of the tutorial we'll perform several analyses using QIIME 2's `q2-longitudinal` {cite:p}`bokulich-q2long-2018` plugin.
These will allow us to track microbiome changes across time on a per-subject basis - something that was harder to do in the ordination plots that we viewed earlier in this tutorial.

#### Preparing our feature table for longitudinal analysis

Before applying these analyses, we're going to perform some additional operations on the feature table that will make these analyses run quicker and make the results more interpretable.

First, we're going to use the taxonomic information that we generated earlier to redefine our features as microbial genera.
To do this, we group (or collapse) ASV features based on their taxonomic assignments through the genus level.
This is achieved using the `q2-taxa` plugin's `collapse` action.

:::{describe-usage}
genus_table, = use.action(
    use.UsageAction(plugin_id='taxa', action_id='collapse'),
    use.UsageInputs(table=filtered_table_4, taxonomy=taxonomy, level=6),
    use.UsageOutputNames(collapsed_table='genus_table')
)
:::

Then, to focus on the genera that are likely to display the most interesting patterns over time (and to reduce the runtime of the steps that come next), we will perform even more filtering.
This time we'll apply prevalence and abundance based filtering.
Specifically, we'll require that a genus's abundance is at least 1% in at least 10% of the samples.

::::{margin}
:::{note}
The prevalence-based filtering applied here is fairly stringent.
In your own analyses you may want to experiment with relaxed settings of these parameters.
Because we want the commands below to run quickly, stringent filtering is helpful for the tutorial.
:::
::::

:::{describe-usage}
filtered_genus_table, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='filter_features_conditionally'),
    use.UsageInputs(table=genus_table, prevalence=0.1, abundance=0.01),
    use.UsageOutputNames(filtered_table='filtered_genus_table')
)
:::

Finally, we'll convert the counts in our feature table to relative frequencies.
This is required for some of the analyses that we're about to perform.

:::{describe-usage}
genus_rf_table, = use.action(
    use.UsageAction(plugin_id='feature_table', action_id='relative_frequency'),
    use.UsageInputs(table=filtered_genus_table),
    use.UsageOutputNames(relative_frequency_table='genus_rf_table')
)
:::

#### Volatility plots

The first plots we'll generate are volatility plots.
We'll generate these using two different time variables.
First, we'll plot based on `week-relative-to-hct`.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='longitudinal', action_id='volatility'),
    use.UsageInputs(table=genus_rf_table, state_column='week-relative-to-hct',
                    metadata=expanded_sample_metadata, individual_id_column='PatientID',
                    default_group_column='autoFmtGroup'),
    use.UsageOutputNames(visualization='volatility_plot_1'),
)
:::

Next, we'll plot based on `week-relative-to-fmt`.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='longitudinal', action_id='volatility'),
    use.UsageInputs(table=genus_rf_table, state_column='week-relative-to-fmt',
                    metadata=expanded_sample_metadata, individual_id_column='PatientID',
                    default_group_column='autoFmtGroup'),
    use.UsageOutputNames(visualization='volatility_plot_2'),
)
:::

#### Feature volatility

The last plots we'll generate in this section will come from a QIIME 2 [pipeline](xref:rachis-glossary-target#term-pipeline) called `feature-volatility`.
These use supervised regression to identify features that are most associated with changes over time, and add plotting of those features to a volatility control chart.

Again, we'll generate the same plots but using two different time variables on the x-axes.
First, we'll plot based on  `week-relative-to-hct`.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='longitudinal', action_id='feature_volatility'),
    use.UsageInputs(table=filtered_genus_table, metadata=expanded_sample_metadata,
                    state_column='week-relative-to-hct', individual_id_column='PatientID'),
    use.UsageOutputNames(filtered_table='important_genera_table_1',
                         feature_importance='genus_importances_1',
                         volatility_plot='genus_volatility_plot_1',
                         accuracy_results='accuracy_results_1',
                         sample_estimator='sample_estimator_1')
)
:::

Next, we'll plot based on `week-relative-to-fmt`.

:::{describe-usage}
use.action(
    use.UsageAction(plugin_id='longitudinal', action_id='feature_volatility'),
    use.UsageInputs(table=filtered_genus_table, metadata=expanded_sample_metadata,
                    state_column='week-relative-to-fmt', individual_id_column='PatientID'),
    use.UsageOutputNames(filtered_table='important_genera_table_2',
                         feature_importance='genus_importances_2',
                         volatility_plot='genus_volatility_plot_2',
                         accuracy_results='accuracy_results_2',
                         sample_estimator='sample_estimator_2')
)
:::

(cit-provenance)=
### Provenance in QIIME 2

#### Wrapping up: documenting your analysis for reproducibility

:::{exercise}
:label: q6

We're now getting close to the end of our analysis.
Over the course of the tutorial we've applied multiple filtering steps to our feature table, and if we were writing this work up for publication it would be essential to accurately describe the filtering steps that we applied, the order in which we applied them, and the parameters that were used for each filter (among many other things).
This likely isn't something you're going to remember off-hand, and for this reason QIIME 2 automatically documents all analysis steps through its [data provenance](xref:rachis-glossary-target#term-data-provenance) tracking system.

To review a QIIME 2 [Result](xref:rachis-glossary-target#term-result)'s data provenance, you can load it in [rachis-view](xref:rachis-glossary-target#term-rachis-view) and click the provenance tab.
From there, you can work backwards through the provenance graph to see each individual step that you ran to get you to that result, beginning with data import into QIIME 2.

Without referring back to the earlier sections of the tutorial, but rather using only the information from the results that you've generated, list each feature table filtering step that we applied in order to get to our [core-metrics ordination plot](#cit-core-metrics).
:::

:::{solution} q6
:class: dropdown

We ran the following filtering steps on the way to the `core-metrics` ordination plot:
1. `qiime feature-table filter-samples` was applied to remove samples that were not assigned to an `autoFmtGroup`.
2. `qiime feature-table filter-samples` was applied to remove samples that were collected outside the range of -10 through +70 days, relative to the nearest HCT event.
3. `qiime feature-table filter-features` was applied to remove features that were present in fewer than two samples.
4. `qiime taxa filter-table` was applied to remove features that were not assigned to a phylum.
5. `qiime feature-table filter-samples` was applied to remove samples that had a total frequency of fewer than 10,000 sequences.
6. `qiime fragment-insertion filter-features` was applied to remove features that could not be inserted into the reference phylogenetic tree.

`qiime boots core-metrics` then rarefied the resulting feature table to 10,000 sequences per sample three times, which would also have removed any samples with fewer than 10,000 sequences (none were left after step 5).
The `qiime feature-table filter-features-conditionally` step from the longitudinal analysis isn't in this plot's provenance, because it was applied to the genus table, which wasn't used to create this plot.

That's a lot of filtering!
Thankfully [`rachis`](https://rachis.org)'s data provenance tracking system keeps track of it all for us in case we forget.
:::

(cit-acknowledgments)=
::::{dropdown} Acknowledgments

#### Thank you to our hosts and our instruction team

We thank our hosts, the [Foundation for Advanced Education in the Sciences (FAES)](https://faes.org/) for their support of the initial workshop for which these materials were developed.

We thank the many instructors who were involved in preparing this content, including the data set and the written and video tutorials.

:::{list-table}
:header-rows: 1

* - Name
  - Affiliation(s)
* - Aeriel Belk
  - Joint Institute for Food Safety and Applied Nutrition, United States Food and Drug Administration and the University of Maryland, USA
* - Nicholas A. Bokulich
  - Laboratory of Food Systems Biotechnology, Institute of Food, Nutrition, and Health, ETH Zürich, Switzerland
* - Evan Bolyen
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Emily Borsom
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - J. Gregory Caporaso
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Colin J. Brislawn
  - Contamination Source Identification / Independent Investigator, USA
* - Kalen Cantrell
  - University of California San Diego, USA
* - Justine Debelius
  - Department of Epidemiology, Johns Hopkins School of Public Health, USA; Centre for Translational Microbiome Research, Department of Microbiology, Tumor, and Cell Biology, Karolinska Institutet, Sweden
* - Matthew Dillon
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Mehrbod Estaki
  - International Microbiome Centre (IMC), University of Calgary
* - Keegan Evans
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Marcus Fedarko
  - Department of Computer Science and Engineering, University of California San Diego, USA
* - Lena Floerl
  - Laboratory of Food Systems Biotechnology, Institute of Food, Nutrition, and Health, ETH Zürich, Switzerland
* - Elizabeth Gehret
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Chloe Herman
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Ben Kaehler
  - School of Science, University of New South Wales, Canberra, Australia
* - Chris Keefe
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Lina Kim
  - Laboratory of Food Systems Biotechnology, Institute of Food, Nutrition, and Health, ETH Zürich, Switzerland
* - Luca Lenzi
  - Centre for Genomic Research, University of Liverpool, United Kingdom
* - Chen Liao
  - Program for Computational and Systems Biology, Memorial Sloan-Kettering Cancer Center, New York, NY, USA
* - Huang Lin
  - Biostatistics and Bioinformatics Branch, Eunice Kennedy Shriver National Institute of Child Health and Human Development (NICHD), USA
* - Jeff Meilander
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Michael S. Robeson II, Ph.D.
  - Department of Biomedical Informatics, University of Arkansas for Medical Sciences, USA
* - Anthony Simard
  - Center for Applied Microbiome Sciences, Pathogen and Microbiome Institute, Northern Arizona University, USA
* - Yoshiki Vazquez-Baeza
  - BiomeSense, USA
:::

#### Thank you to our funders

The QIIME 2 project has been funded by:
* The National Cancer Institute:
  * [Informatics Technology for Cancer Research](https://itcr.cancer.gov/) (1U24CA248454-01)
  * [The Partnership for Native American Cancer Prevention](https://in.nau.edu/nacp/) (U54CA143925 and U54CA143924)
* Chan-Zuckerberg Initiative Essential Open Source Software for Science

[Jupyter Book](https://jupyterbook.org) is funded by the Alfred P. Sloan Foundation.

The preparation and dissemination of the data used in this tutorial was funded in part by the National Institutes of Health (NIH) grants U01 AI124275, R01 AI137269 and U54 CA209975 to Joao B. Xavier.

QIIME 2 was initially developed with support from the National Science Foundation ([1565100](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1565100)).

::::

% The classifier footnote is taken from the gut-to-soil tutorial; its genus- and species-level figures were measured on that tutorial's sequences, not this one's.

[^classifier-training-defaults]: The two non-default parameters passed to `fit-classifier-naive-bayes` here are `feat_ext__n_features` (default 8192) and `classify__chunk_size` (default 20000).
 `feat_ext__n_features` sets the size of the hashed k-mer feature space: every 7-mer in a reference sequence is hashed into one of this many buckets, so a smaller value means more distinct k-mers share a bucket and the classifier has less information to separate similar taxa.
 `classify__chunk_size` sets how many reference sequences are passed to the classifier at a time during training; each chunk is expanded into a dense sequences × classes label matrix, so this controls a transient memory peak during training.
 `chunk_size` has no effect on the resulting classifier: models trained with different chunk sizes are identical.
 `n_features` does affect the classifier.
 With this reference, reducing it from 8192 to 2048 roughly halves the memory needed to train and to run the classifier, but on the sequences in this tutorial it also reduces the number of ASVs classified to genus level by about a quarter and to species level by about half; the assignments that are made agree with the default classifier's, so the cost is resolution rather than error.
 When training your own classifier, leave both parameters at their defaults unless you run out of memory.
 If you do, note that reducing `chunk_size` alone made little difference to peak memory in our testing; the memory saving comes mainly from `n_features`, and the two together reduce it further.
 Reducing the number of classes (for example, by collapsing the reference taxonomy to genus level with `rescript edit-taxonomy`) or using a pre-trained classifier from the [rachis-library](https://library.rachis.org) are alternatives that avoid this trade-off.
 This footnote text, the parameter modifications made for classifier training in the tutorial, and the analyses described here were prepared with AI assistance.
