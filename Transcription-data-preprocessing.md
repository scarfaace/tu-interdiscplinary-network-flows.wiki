Once we generate NTFT (Network Traffic Flows Transcriptions) data files, we do the following pre-processing on them before fitting a model:

1. Cut transcriptions at Xth (now at 250 000th) character for each data file.
2. Extract attacks from the NTFT data files into another file (let's call it attacks data).
3. Subsample 7500 non-attack entries from each NTFT data file and merge them into one file (let's call it non-attacks data).