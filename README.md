# A hybrid action observation and motor imagery EEG dataset for decoding four-class fine hand movement intentions

## What this dataset is

Raw EEG BIDS dataset: A hybrid action observation and motor imagery EEG dataset for decoding four-class fine hand movement intentions. This deposit contains 30 participant(s); 239 EEG recording(s); task(s): motorimagery. Source record: https://doi.org/10.6084/m9.figshare.33173546.v4 (version 4, CC-BY-4.0, Figshare).

## Scope and content

- Source: Figshare article 33173546 v4, 30 participants with 32-channel EEG sampled at 500 Hz during action-observation and motor-imagery fine-hand-movement tasks (8 blocks of 20 trials, 4800 trials total). Source includes edffile.zip (239 EDF + 1 duplicate), sourcedata.zip (raw?), code.zip, soucedata_events.zip.
- Converted: 30 participants, 239 EDF recordings (one per run, para condition), task motorimagery, run labels preserve source run numbers (01-08). 32 channels (EEG). Sampling: acquisition 500 Hz, deposited 500 Hz.
- Omitted: duplicate recording edffile/sub-10/Sub10-05-para1-AOBCI-eeg.edf byte-identical to Sub10-04-para2-AOBCI-eeg.edf (omitted to avoid duplicate), source event archive, code archive, sourcedata.zip (not converted, referenced by DOI). No speech audio.

## Participants

- Upstream states 30 participants. This BIDS tree contains 30 participants (sub-01..sub-30) matching source. Each sub- label corresponds to one real person. participants.tsv 30 rows.

## Task and labels

- task-motorimagery: hybrid action observation and motor imagery of four-class fine hand movements (as per Figshare description). Run labels 01-08 per participant for blocks, para conditions (para1-para4?) encoded in source filenames but not as BIDS labels. Session absent.

## Recording details

- Device: 32-channel EEG, 500 Hz (task-motorimagery_eeg.json)
- Duration: total ~9.67 hours across 239 recordings (header-measured from 239 EDF, average ~2-3 min per run)
- Filtering: raw (no preprocessing stated upstream)

## Ethics

exempt: No IRB/ethics committee approval sentence found in Figshare record 33173546 nor in source files; record states only that all participants signed informed consent before data collection, healthy subjects, non-invasive EEG action observation/motor imagery - reported as absent

Source: Figshare record 33173546 description states "All participants signed informed consent before data collection." No approving committee/IRB name or approval number found in record or linked files.

## License

CC-BY-4.0 as per pinned source release https://doi.org/10.6084/m9.figshare.33173546.v4 (Figshare article, Yang et al. 2026).

## Source citation

Versioned DOI https://doi.org/10.6084/m9.figshare.33173546.v4, title "A hybrid action observation and motor imagery EEG dataset for decoding four-class fine hand movement intentions", authors Zongchuan Yang, Xingyu Wen, Xin Zhang, published 2026-09-08. Authors in dataset_description.json match registry order (Yang, Wen, Zhang).

## Conversion

Converted to BIDS raw EEG using framework, preserving EDF signal data, replacing fixed-header day-level dates with neutral dates for privacy screening (durations unchanged).

## Privacy

EDF fixed-header dates replaced with neutral dates (01.01.00). No patient names/birthdates in converted files (screen clean). No speech audio.

