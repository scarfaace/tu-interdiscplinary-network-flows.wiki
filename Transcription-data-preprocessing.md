Once we generate NTFT (Network Traffic Flows Transcriptions) data files, we do the following pre-processing on them before fitting a model (e.g. Random Forest):

1. Extract attacks from the NTFT data files into another file (let's call it attacks data). Altogether there are ~328 attacks.
2. Subsample 7500 non-attack entries from each NTFT data file and merge them into one file (let's call it non-attacks data). This makes 37500 non-attacks in total.
3. Cut attack data and non-attack data transcriptions at Xth (now at 250 000th) character for each data file.

## Data Flow model of the text above:
![Data flow model](https://github.com/scarfaace/tu-interdiscplinary-network-flows/blob/main/wiki/img/data-flow.jpg)