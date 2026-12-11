# AI-Generated Speech Detection Under Compression

Mark Jachura, CSC 8000, Villanova University

I compared RMS/MFCC features with Wav2Vec 2.0 embeddings to detect genuine and
spoofed speech. I also tested MP3 compression at 64 and 32 kbps.

## Set up the project on Windows

1. Download and run the [Miniconda Windows installer](https://www.anaconda.com/docs/getting-started/miniconda/install#windows-installation). If prompted, choose **Just Me** and keep the default options.
2. Install **Visual Studio Code** and add Microsoft's **Python** and **Jupyter** extensions.
3. On this GitHub page, choose **Code > Download ZIP**, then right-click the downloaded ZIP and choose **Extract All**.
4. Open **Anaconda Prompt (Miniconda)** from the Windows Start menu. Run the setup commands below in that prompt. Run each command on its own line and wait for it to finish.

### Find the extracted project folder

```bat
conda --version
cd /d "%USERPROFILE%\Downloads\CSC8000_Speech_Detection-main"
dir environment.yml
```

The first command should print the Conda version. If you extracted the ZIP elsewhere, use that path in the cd command. If dir reports **File Not Found**, search Downloads from Anaconda Prompt:

```bat
dir /s /b "%USERPROFILE%\Downloads\environment.yml"
```

Use `cd /d` with the quoted folder path from the search result, leaving off the final `\environment.yml`. ZIP extraction can create a second CSC8000_Speech_Detection-main folder inside the first. Run `dir environment.yml` again and continue once it lists the file.

### Create the environment and register the notebook kernel

```bat
conda create -n csc8000-speech --override-channels -c defaults python=3.9.25 libffi=3.4.4 pip
conda activate csc8000-speech
python -c "import ctypes; print('ctypes works')"
```

If Conda asks **Proceed ([y]/n)?**, type **y** and press Enter. After activation, the prompt should start with **(csc8000-speech)**. The last command should print **ctypes works**. The libffi pin avoids a Windows DLL error encountered during setup.

In the same activated Anaconda Prompt, install the project dependencies (including `ipykernel`), check them, and register the kernel:

```bat
conda env update -n csc8000-speech -f environment.yml
python -m pip check
python -m ipykernel install --user --name csc8000-speech --display-name "CSC 8000 Speech"
```

Proceed after `pip check` reports **No broken requirements found** and the kernel registration reports **Installed kernelspec csc8000-speech**.

If the environment already exists, start with `conda activate csc8000-speech`. If the ctypes check reports a DLL error, install the pinned libffi version and repeat the check before continuing.

```bat
conda install -n csc8000-speech --override-channels -c defaults libffi=3.4.4
```

Conda environments are stored separately from the extracted project. To repeat setup alongside a working installation, substitute `csc8000-speech-test` for `csc8000-speech` throughout these commands and use **CSC 8000 Speech Test** as the display name and notebook kernel.

## Run the final analysis in VS Code

Use **File > Open Folder** to open the same folder where `dir environment.yml` succeeded. Open the first notebook and use **Select Kernel** in the top right to choose **CSC 8000 Speech**. If VS Code was already open during registration, close and reopen it to refresh the kernel list.

If VS Code asks for `ipykernel`, return to Anaconda Prompt, activate `csc8000-speech`, and rerun the dependency installation and kernel registration above. A kernel registered from an unactivated terminal can point to a different Python installation. All Conda commands for this guide run in Anaconda Prompt. VS Code's PowerShell terminal is optional for running the notebooks.

Select **CSC 8000 Speech** in each notebook and use **Run All** in this order:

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
