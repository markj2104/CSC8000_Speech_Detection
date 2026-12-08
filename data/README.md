# Data

Source: ASVspoof 5, https://zenodo.org/records/14498691
Copyright (c) 2024 ASVspoof5 organizing committee.

Contains information from ASVspoof 5, available under the Open Data Commons
Attribution License: https://opendatacommons.org/licenses/by/1.0/
The genuine audio also uses CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
Original notices: https://zenodo.org/records/14498691/files/README.txt
License text: https://zenodo.org/records/14498691/files/LICENSE.txt

I selected 2,000 genuine and 2,000 spoofed recordings and created a speaker-based
train/test split. The selected FLAC files are unchanged. Compressed test versions
and feature tables were created for this project. The temporary MP3s from the
traditional-feature experiment were not kept; notebook 05 recreates them.

The audio ZIP supplies the exact selected FLAC files and retained Wav2Vec MP3s.
The full original archive is not needed to run the saved-feature notebooks.

Citation: Wang et al. (2024), ASVspoof 5: Crowdsourced speech data, deepfakes,
and adversarial attacks at scale. https://doi.org/10.21437/ASVspoof.2024-1
The original data are supplied without warranty; see the upstream notices.

`metadata/archive_recordings.csv` lists the 36,500 recording IDs in the original
downloaded archive. The six unchanged examples in `data/exploratory_audio`
come from the same source. `exploration/audio_features_200.csv` contains the
earlier pilot features; it is separate from the final 4,000-recording tables.
