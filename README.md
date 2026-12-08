# AI-Generated Speech Detection Under Compression

Mark Jachura, CSC 8000, Villanova University

I compared RMS/MFCC features with Wav2Vec 2.0 embeddings to detect genuine and
spoofed speech. I also tested MP3 compression at 64 and 32 kbps.

## Run the final analysis

Create the environment from a terminal in this project folder:

```text
conda env create -f environment.yml
conda activate csc8000-speech
python -m ipykernel install --user --name csc8000-speech --display-name "CSC 8000 Speech"
```

Open these notebooks in VS Code or Jupyter, select **CSC 8000 Speech**, and run
each from top to bottom in this order:

1. `notebooks/01_data_overview.ipynb` - Check the data and calculate summaries.
2. `notebooks/02_traditional.ipynb` - Train and test the RMS/MFCC models.
3. `notebooks/03_wav2vec.ipynb` - Train and test the Wav2Vec-feature models.
4. `notebooks/04_figures_and_tables.ipynb` - PCA, K-Means, and the figures.

All the analysis code is directly in the notebooks. These notebooks use the
included feature CSVs and train the classifiers again. They do not need the
audio ZIP or a download of the Wav2Vec model. Results are saved in `results`.

The final experiment uses 4,000 recordings: 3,182 for training and 818 for
testing. No speaker appears in both sets. Different scikit-learn versions can
slightly change the K-Means groups.

## Run the earlier exploration

The notebook `exploration/voice_spoofing_analysis.ipynb` contains the earlier
metadata checks, waveforms, Seaborn charts, and 200-recording pilot. Its pilot
results are separate from the final experiment. Create its audio environment:

```text
conda env create -f environment-audio.yml
conda activate csc8000-audio
python -m ipykernel install --user --name csc8000-audio --display-name "CSC 8000 Audio Extraction"
```

Select **CSC 8000 Audio Extraction** and run the exploration notebook from top
to bottom. The six audio examples are in `data/exploratory_audio`, and the saved pilot
features are in `exploration`, so this does not need the large audio ZIP. Its outputs go in
`results/exploration`. Leave `REBUILD_PILOT = False` to use the saved pilot CSV.

## Original audio and optional feature extraction

The original recordings are supplied separately as **CSC8000_Exact_Audio.zip**.
Extract it into this project folder. It supplies:

- `data/raw/original` - the exact 4,000 selected FLAC recordings.
- `data/raw/mp3_64kbps` - the 818 retained MP3 test recordings at 64 kbps.
- `data/raw/mp3_32kbps` - the 818 retained MP3 test recordings at 32 kbps.

The large audio files are excluded from Git. The six small exploration examples in `data/exploratory_audio`
are included in the code repository. The full 7.5 GB archive is not needed.

`notebooks/05_rebuild_from_audio.ipynb` shows the extraction code. Traditional
RMS/MFCC extraction uses **CSC 8000 Audio Extraction**, including FFmpeg.
Wav2Vec extraction uses **CSC 8000 Speech**. The notebook explains when to switch
kernels and restart. Start with its two-recording check; full extraction takes
longer. The first Wav2Vec extraction may download its pretrained weights.

The original temporary MP3s for the traditional experiment were not kept;
notebook 05 recreates them. The retained Wav2Vec MP3s are supplied unchanged.

## Files

- `notebooks` - Final analysis and optional audio extraction.
- `exploration` - Earlier notebook and saved pilot features.
- `data` - Source metadata, saved archive IDs, and feature CSVs.
- `results` - Summary tables, predictions, metrics, figures, and two original
  comparison files in `results/reference`.

Data source and license information: [data/README.md](data/README.md).


Download the exact audio files: [CSC8000_Exact_Audio.zip](https://github.com/markj2104/CSC8000_Speech_Detection/releases/download/v1.0/CSC8000_Exact_Audio.zip).
