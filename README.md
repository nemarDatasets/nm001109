[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001109-blue)](https://doi.org/10.82901/nemar.nm001109)

# Championship of Standstill 2017 (NM2017): motion capture of groups standing still to auditory stimuli

Source repository: https://zenodo.org/records/22035389 (DOI: 10.5281/zenodo.22035389).
Associated publication: Gonzalez-Sanchez, Zelechowska & Jensenius (2018), Frontiers in Psychology, DOI: 10.3389/fpsyg.2018.01382.

This BIDS Motion dataset contains 200 Hz Qualisys Oqus optical motion capture of head movement (3D position in m) from 71 participants recorded across 13 standing-still sessions (7.1000 hours total) alternating silence and three musical stimuli.

## Ethics
The study obtained ethical approval from the Norwegian Center for Research Data (NSD), with the project identification number NSD2457.

## Conversion Notes
- Split multi-participant group motion capture exports (`mocap_data/A0001.tsv`..`A0013.tsv`) per `participant_marker_key.tsv` into individual BIDS Motion subject directories (`sub-A01`..`sub-M12`), converting coordinates from mm to SI m.
- Attached group-specific alternating silence/music segment timing from `sound_data/segments.tsv`.
