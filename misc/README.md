# Audio Hacking & Speech Processing
## GitHub Repos, Papers & Personal Notes — Lydia's Thesis Setup

> Re-run `setup_audio_hacking.py` to update clones and retry paper downloads.
>
> **Repos**  → `/home/lydia/thesis/_tools/audio_hacking/`
> **Papers** → `/home/lydia/thesis/01_literature/audio_hacking/<topic>/`

---

## Thesis lineage

```
Xenakis / Luque DSS           stochastic density of sound masses
Kazazis AUDESSY               descriptor space navigation
Driedger NMF mosaicing        Let It Bee, W×H=V spectrogram logic
YOUR NMF project              speech from nature (NMF on speech sources)
SampleBrain                   concatenative, hackable, Aphex Twin collab
naotokui/latentgranular       latent granular, neural codec space  ← NEW
Wyse DACodecMorphing          codec latent space morphing
YOUR THESIS                   phoneme-organised latent space
                              opera corpus, spatial navigation
                              perceptual boundary of voice
```

---

## Repos


### NMF & Audio Mosaicing

| Repo | Note | Ideas |
|------|------|-------|
| [d-kitamura_audioMosaicingNmf](https://github.com/d-kitamura/audioMosaicingNmf) | MATLAB NMF audio mosaicing — Let It Bee with pitch shifting via TSM toolbox. Driedger et al. ISMIR 2015. Readable .m fil | Could I swap in opera vowel spectrograms as W and use NMF to find phoneme-like activations H? The MATLAB here is very re |
| [ctralie_LetItBee](https://github.com/ctralie/LetItBee) | Python port of Driedger Let It Bee. Uses librosa. KL-divergence NMF with sparse diagonal constraints. NMF.py is the key  | Musaicing.py is immediately runnable. Try opera vowels as source corpus, spoken sentence as target. Does routing go thro |
| [ctralie_PZLetItBee](https://github.com/ctralie/PZLetItBee) | LetItBee with polyphony and zero constraints on NMF update rules. | Polyphony constraint = how many phoneme components active per frame. Relevant to deciding how many vowels can sound simu |
| [groupmm_libnmfd](https://github.com/groupmm/libnmfd) | Official Python NMF toolbox from AudioLabs Erlangen (Müller lab). Convolutive NMF (NMFD), diagonal NMF, drum separation, | Run demoAudioMosaicingContinuityNMF.ipynb first. Then substitute a speech recording as target. |
| [ZahraBenslimane_SoundSourceSeparation_NMF](https://github.com/ZahraBenslimane/SoundSourceSeparation_usingNMF) | NMF source separation — Jupyter notebook, extracts piano notes from mixture. Clean implementation with Medium article ex | Reading this = fastest way to understand what NMF basis vectors represent. What are the 'notes' of a vowel? Formant reso |


### Concatenative & Corpus-Based Synthesis

| Repo | Note | Ideas |
|------|------|-------|
| [ctralie_TheConcatenator](https://github.com/ctralie/TheConcatenator) | Post-LetItBee real-time concatenative synthesis using particle filtering. musaic.py --target mic enables live microphone | Real-time mode with --target mic is the key demo hook. Could feed opera recording as corpus, speak/sing as target in rea |
| [ctralie_FrequencyTrackingConcatenation](https://github.com/ctralie/FrequencyTrackingConcatenation) | Frequency-tracking-guided concatenative synthesis. Tracks spectral peaks across frames to constrain corpus selection. IS | Frequency tracking = implicit formant tracking? Check if F1/F2 trajectories can steer corpus selection through a vowel s |
| [aeiouaeiouaeiouaeiouaeiouaeiou_samplebrain](https://github.com/aeiouaeiouaeiouaeiouaeiouaeiou/samplebrain) | SampleBrain — Aphex Twin & Dave Griffiths. Chops audio into brain of blocks connected by similarity, matches target in r | Load opera vowel recordings as brain, speak as target. No coding needed. First experiment to run. |
| [benhackbarth_audioguide](https://github.com/benhackbarth/audioguide) | Full Python+Csound concatenative synthesis (Ben Hackbarth, IRCAM). Hierarchical descriptor matching. Max/Logic/Reaper ou | AudioGuide uses MFCCs, pitch, loudness. Add F1/F2 as custom descriptors for phoneme-organised corpus navigation. |
| [Pezz89_PySoundConcat](https://github.com/Pezz89/PySoundConcat) | Python granular+concatenative synthesis with k-d tree descriptor matching. Lightweight. | — |
| [sannawag_Mashup_synthesis_lit_review](https://github.com/sannawag/Mashup-synthesis-lit-review) | Literary review on mashup / concatenative synthesis — maps the field well. | — |


### Formant / Vowel / Speech

| Repo | Note | Ideas |
|------|------|-------|
| [YannickJadoul_Parselmouth](https://github.com/YannickJadoul/Parselmouth) | Praat in Python. Burg formant tracking, pitch, LPC, source-filter synthesis. pip install praat-parselmouth — essential s | Extract F1/F2 from opera recordings, plot vowel space, compare across singers and languages. Step 1 of the thesis experi |
| [alicagank_VowSpace](https://github.com/alicagank/VowSpace) | Desktop GUI for F1/F2 vowel space visualisation across languages. Supports Bark/Mel/ERB normalisation. Built on Parselmo | Import opera singer recordings, visualise vowel space. Compare to IPA cardinal vowels. Where is the opera vowel space re |
| [IParraMartin_PraatSimplifier](https://github.com/IParraMartin/PraatSimplifier) | Batch F1–F4 extraction to CSV + formant plots via Parselmouth. CLI tool. | — |
| [groupmm_libf0](https://github.com/groupmm/libf0) | F0 estimation: YIN, pYIN, SWIPE, MELODIA. pip install libf0 | — |
| [yluo42_ELEN4810_Fall_2015](https://github.com/yluo42/ELEN4810_Fall_2015) | Yi Luo (now Tencent AI Lab) 2015 Columbia course project. YIN + pYIN + singing transcription in Python. Tiny and readabl | Reading someone's course implementation of pYIN is the fastest way to understand the algorithm before using the polished |
| [neuro_team_femto_cleese](https://github.com/neuro-team-femto/cleese) | CLEESE — randomises pitch/loudness/timbre/speed of speech via phase vocoder. Designed for psychoacoustics experiments. p | Generate many randomised versions of a vowel. At what threshold of formant shift does it stop sounding like the original |
| [mmorise_World](https://github.com/mmorise/World) | WORLD vocoder — separates F0 + spectral envelope (formants) + aperiodicity. The workhorse for formant manipulation witho | Extract formants from Italian opera vowels. Transplant onto Finnish speech. Does it sound like Finnish vowels with Itali |
| [JeremyCCHsu_PyWorldVocoder](https://github.com/JeremyCCHsu/Python-Wrapper-for-World-Vocoder) | PyWorldVocoder — Python wrapper for WORLD. pip install pyworld wav2world(x, fs) returns f0, sp (spectral envelope), ap ( | — |
| [rabitt_ismir2017_deepsalience](https://github.com/rabitt/ismir2017-deepsalience) | Deep learning for F0 salience in polyphonic audio (Bittner ISMIR 2017). 93 stars. | Apply to opera recordings — do vowels constrain pitch range of melismatic runs? |
| [groupmm_textalignsynth](https://github.com/groupmm/textalignsynth) | Speech-based auditory display — synthesis driven by phoneme alignment (2025). | Drive synthesis from a phoneme transcript of an opera libretto. Libretto text → phoneme sequence → audio synthesis. |


### Time-Scale Modification

| Repo | Note | Ideas |
|------|------|-------|
| [lostanlen_longwind](https://github.com/lostanlen/longwind) | Concatenates audio into very long files. Used by Florian Hecker for a 51-hour piece. Simple Python + sox. The Xenakis vo | Concatenate all /a/ vowels from an opera. How long until it becomes texture? |
| [meinardmueller_libtsm](https://github.com/meinardmueller/libtsm) | Official Python TSM Toolbox by Meinard Müller. OLA, WSOLA, phase vocoder, pitch shifting. pip install libtsm | — |
| [KAIST_PyTSMod](https://github.com/KAIST-MACLab/PyTSMod) | OLA, WSOLA, TD-PSOLA, PV-TSM (ISMIR 2020 LBD). TD-PSOLA preserves formants during pitch shifts. pip install pytsmod | Stretch vowels with TD-PSOLA while preserving formants. Combine with NMF: stretch only vowel components. |
| [lewark_pvc](https://github.com/lewark/pvc) | Minimal Python phase vocoder with pitch shifting AND formant correction. | — |
| [zygurt_TSM](https://github.com/zygurt/TSM) | TSM for MATLAB — FESOLA, NFC-TSM, frequency-dependent stretching. | — |


### DDSP & Differentiable Synthesis

| Repo | Note | Ideas |
|------|------|-------|
| [ctralie_ddsp](https://github.com/ctralie/ddsp) | Vanilla DDSP in PyTorch using torchcrepe. Differentiable oscillators + formant filters. | Backprop through the synthesiser — train it to extend vowel regions while preserving the formant envelope. The Xenakis i |
| [ctralie_ddsp_singing_vocoders](https://github.com/ctralie/ddsp-singing-vocoders) | SawSing ISMIR 2022. DDSP glottal source + formant resonances. Separates source from filter cleanly. | Freeze the filter (formants), swap the source across languages. Italian formants + Finnish excitation? |
| [ctralie_golf](https://github.com/ctralie/golf) | DDSP-based neural voice synthesiser fork. Lightweight Jupyter notebook. | — |
| [ctralie_drumblender](https://github.com/ctralie/drumblender) | Fork — sinusoidal modelling + DDSP noise + neural source filter for percussion. | Source-filter applied to percussion. Same architecture could work for separating voiced (vowel) from unvoiced (consonant |
| [magenta_ddsp](https://github.com/magenta/ddsp) | Original Google/Magenta DDSP. Differentiable oscillators, filters, reverb, noise. pip install ddsp | DDSP autoencoder trained on opera vowels = differentiable vowel synthesiser. Interpolate in latent space = smooth morphi |
| [lostanlen_scrapl_ddsp](https://github.com/lostanlen/scrapl-ddsp) | Scattering Random Paths as Loss for DDSP — wavelet scattering as perceptual loss. Alternative to Griffin-Lim for resynth | Scattering loss penalises timbral texture differences rather than spectrogram pixels. Better loss for vowel resynthesis. |


### Latent Neural Audio (VAE / Codecs)

| Repo | Note | Ideas |
|------|------|-------|
| [naotokui_latentgranular](https://github.com/naotokui/latentgranular) | Latent Granular Resynthesis using Neural Audio Codecs (ISMIR 2025 LBD, Tokui & Baker). Codec latent space instead of spe | The codec latent space bridges Driedger mosaicing and the thesis. What happens if the corpus is phoneme-segmented opera? |
| [ctralie_dance_diffusion](https://github.com/ctralie/dance-diffusion) | Dance diffusion fork — generative model trainable on arbitrary audio. | Train on opera vowels only. What does it hallucinate? Phoneme dreams? |
| [ctralie_RAVE](https://github.com/ctralie/RAVE) | Ctralie fork of acids-ircam/RAVE. Useful to compare modifications. | — |
| [acids_ircam_RAVE](https://github.com/acids-ircam/RAVE) | Realtime Audio VAE (IRCAM, Caillon & Esling). Train on corpus, navigate latent space live in Max/MSP via nn~ plugin. Has | Train RAVE on opera vowels only. Latent space will cluster by vowel. Navigate in real-time with a controller = spatial p |


### Spatial / Multichannel

| Repo | Note | Ideas |
|------|------|-------|
| [ctralie_Audio2AudioEchoes](https://github.com/ctralie/Audio2AudioEchoes) | Audio-to-audio transformation using room impulse responses / echoes. 7 stars. | Room acoustics as transformation parameter — could simulate distributing phoneme components across different spatial pos |
| [yluo42_TAC](https://github.com/yluo42/TAC) | Transform-Average-Concatenate — end-to-end ad-hoc beamforming (Yi Luo, Tencent). 304 stars. Intelligently combines signa | TAC for the inverse problem: given N decomposed phoneme components, how do you assign them optimally to N speakers/chann |


### Perceptual / Weird Experiments

| Repo | Note | Ideas |
|------|------|-------|
| [ctralie_AudioCurveSteganography](https://github.com/ctralie/AudioCurveSteganography) | Hides geometric curves inside audio signals. Encodes hidden structure into sound. | What if the curve is the F1/F2 vowel trajectory hidden inside resynthesised audio? |
| [ctralie_FaceJam](https://github.com/ctralie/FaceJam) | Face-driven music synthesis. HAMR 2018 best code winner. Face tracking drives audio synthesis parameters in real time. | Replace face with phoneme classifier — mouth shape → phoneme class → corpus selection. FaceJam already does this implici |
| [ctralie_shapevocoders](https://github.com/ctralie/shapevocoders) | Shape-driven vocoders — alternative parameterisations for synthesis. | Shape = vowel formant trajectory? Parameterise synthesis by IPA vowel chart coordinates (F1/F2) rather than spectral bin |
| [ctralie_pyImageAnalogies](https://github.com/ctralie/pyImageAnalogies) | Image analogies in Python. 4 stars. Visual texture transfer. Image analogies : visual textures :: audio mosaicing : soni | — |
| [ctralie_PixInWav](https://github.com/ctralie/PixInWav) | Hide image data in audio via psychoacoustic steganography. | Psychoacoustic steganography = exploiting perceptual boundaries. Directly relevant to the thesis question: when does som |
| [ctralie_EchoHiding](https://github.com/ctralie/EchoHiding) | Echo hiding — watermarking via cepstral manipulation. | — |
| [ctralie_StippleTunes](https://github.com/ctralie/StippleTunes) | Audio-visual experiments — stipple art driven by audio features. | — |
| [ctralie_Sonification](https://github.com/ctralie/Sonification) | Jupyter notebooks for sonification experiments. | — |
| [lcrespom_Modulator](https://github.com/lcrespom/Modulator) | Graphical modular synthesiser in the browser — Web Audio API. No install needed. Live: https://lcrespom.github.io/synth/ | Prototype a formant filter chain in the browser without writing code. Patch: oscillator → formant filter × 3 → output. L |


### MIR Analysis Tools

| Repo | Note | Ideas |
|------|------|-------|
| [ctralie_GraphDitty](https://github.com/ctralie/GraphDitty) | Similarity network fusion for audio self-similarity matrices. JS tools to play spring graph structures synchronised to a | Self-similarity matrix of opera vowels = structure of the phoneme space. Which vowels are adjacent in the corpus? |
| [ctralie_linmdtw](https://github.com/ctralie/linmdtw) | Linear memory parallelisable DTW. Also FastDTW and MrMsDTW. 63 stars. | DTW between phoneme sequences across languages — measure how different the temporal structure of vowel runs is in Italia |
| [ctralie_GeometricCoverSongs](https://github.com/ctralie/GeometricCoverSongs) | Geometry features for cover song identification. 24 stars. | — |
| [ctralie_versionalignmentrebirth](https://github.com/ctralie/versionalignmentrebirth) | Version alignment — aligning multiple performances of the same piece. | — |
| [ctralie_mirdagstuhl](https://github.com/ctralie/mirdagstuhl) | MIR Dagstuhl seminar materials — HTML notebooks. | — |
| [marl_medleydb](https://github.com/marl/medleydb) | MedleyDB — annotated multitrack recordings (Bittner et al. ISMIR 2014). Audio on Zenodo (free, requires permission reque | — |
| [mir_dataset_loaders_mirdata](https://github.com/mir-dataset-loaders/mirdata) | Unified MIR dataset loaders — MedleyDB, RWC, MAPS, etc. pip install mirdata | — |
| [rabitt_drum_swap](https://github.com/rabitt/drum-swap) | Swaps one drum track for another in a multitrack. Mental model for phoneme-component swapping. | drum-swap : percussion :: phoneme-swap : speech. Decompose → select component → replace with component from different co |
| [groupmm_libsoni](https://github.com/groupmm/libsoni) | Sonification toolbox (Müller lab) — turns MIR annotations into sound. | — |
| [meinardmueller_synctoolbox](https://github.com/meinardmueller/synctoolbox) | DTW-based music synchronisation. pip install synctoolbox | — |


---

## Quick-start experiments (ordered by effort)

1. **5 min** — Open https://huggingface.co/spaces/naotokui/latentgranular
   Drop in an opera vowel. Drop in speech. Listen to the crossfade.

2. **15 min** — `ctralie_LetItBee/`
   `python Musaicing.py --source opera.mp3 --target speech.wav --result out.wav`

3. **30 min** — `ctralie_TheConcatenator/`
   `python musaic.py --corpus opera.mp3 --target mic --particles 1000 --pd 0.95`
   Live mosaicing — speak into mic while opera plays as corpus.

4. **1 hour** — `groupmm_libnmfd/` notebooks
   Run `demoAudioMosaicingContinuityNMF.ipynb` with your own audio.

5. **2 hours** — `YannickJadoul_Parselmouth/`
   Extract F1/F2 from opera vowels. Plot vowel space. Compare to IPA chart.

6. **Day** — Load opera vowels into SampleBrain (no code needed).
   Brain = opera corpus. Target = speech. Just tweak and listen.

---

## Key Papers

### NMF & Audio Mosaicing
- Driedger, Prätzlich, Müller — Let It Bee: Towards NMF-Inspired Audio Mosaicing (ISMIR 2015)
- Driedger, Müller — TSM Toolbox (DAFx 2014)
- Driedger, Müller — A Review of Time-Scale Modification (Applied Sciences 2016)
- Lee, Seung — Algorithms for NMF (NIPS 2000)
- Virtanen — Monaural Source Separation by NMF (IEEE TASLP 2007)
- Smaragdis — Non-Negative Matrix Factor Deconvolution (ICA 2004)

### Concatenative Synthesis (Schwarz lineage)
- Schwarz — A System for Data-Driven Concatenative Sound Synthesis (DAFx 2000)
- Schwarz et al. — Real-Time Corpus-Based Concatenative Synthesis with CataRT (DAFx 2006)
- Schwarz — Corpus-Based Concatenative Synthesis (IEEE SPM 2007) [paywall]
- Schwarz, Hackbarth — Navigating Variation: Composing for Audio Mosaicing (ICMC 2012)
- Schwarz — Spatializing Timbre with Corpus-Based Concatenative Synthesis (ICMC 2010)
- Hackbarth, Schnell, Esling, Schwarz — Composing Morphology (Contemporary Music Review 2013)
- Beller, Schwarz et al. — Hybrid Concatenative Synthesis on Intersection of Music and Speech (JIM 2005)
- André, Fourer, Schwarz — DJ Mix Transcription with Multi-Pass NMF (arXiv 2024)

### Latent Neural Audio
- Tokui, Baker — Latent Granular Resynthesis Using Neural Audio Codecs (ISMIR 2025 LBD)
  DEMO: https://huggingface.co/spaces/naotokui/latentgranular
- Caillon, Esling — RAVE (arXiv 2021)
- Esling et al. — Perceptually-Regularized Variational Timbre Spaces (ISMIR 2018)

### DDSP & Differentiable Synthesis
- Engel et al. — DDSP: Differentiable Digital Signal Processing (ICLR 2020)
- Wu et al. — SawSing: DDSP Singing Voice Synthesiser (ISMIR 2022)
- Nercessian — Differentiable WORLD Synthesizer + Audio Style Transfer (ISMIR 2022 LBD)

### Formant / Vowel / Speech
- Jadoul et al. — Introducing Parselmouth (J. Phonetics 2018)
- Griffin, Lim — Signal Estimation from Modified STFT (IEEE 1984)
- Molina — Voice2Tuba: Transforming Singing Voice into a Musical Instrument (2016) ← most relevant
- Burred et al. — CLEESE: Open-Source Audio Transformation Toolbox (PLoS ONE 2019)

---

## Manual Downloads Required

- **Schwarz 2007 — Corpus-Based Concatenative Synthesis, IEEE Signal Processing Magazine (login required — try Google Scholar, ResearchGate, or Sci-Hub)**
  → `concatenative_synthesis/schwarz2007_corpus_based_ieee_spm.pdf`
  → https://ieeexplore.ieee.org/document/4117931

- **Molina 2017 PhD Thesis — Singing Information Processing (download button on his publications page)**
  → `formant_vowel_speech/molina2017_phd_thesis_singing_information_processing.pdf`
  → https://emilio-molina.github.io/publications/

- **Schwarz 2025 — Spaces of Spaces: Navigation in Corpora of Room Impulse Responses (SMC 2025)**
  → `latent_neural_audio/schwarz2025_spaces_of_spaces_rir.pdf`
  → https://www.smcnetwork.org/smc2025

- **Tokui & Baker — Latent Granular Resynthesis DEMO (not a paper) Open this in browser. Drop in opera audio. Drop in speech. Listen to crossfade.**
  → `latent_neural_audio/OPEN_IN_BROWSER_latentgranular_huggingface_demo.txt`
  → https://huggingface.co/spaces/naotokui/latentgranular


---

## HAMR & ISMIR

| Link | What |
|------|------|
| [HAMR 2014](https://labrosa.ee.columbia.edu/hamr_ismir2014/proceedings/) | Audio Mosaicing hack (Praetzlich & Driedger), karaoke, gesture mapping |
| [HAMR 2015](https://labrosa.ee.columbia.edu/hamr_ismir2015/proceedings/) | DeepDreamEffect — spectrogram → neural dream → Griffin-Lim |
| [HAMR 2020](https://www.ismir2020.net/hamr/) | Meowify, chord graph hacks |
| [ISMIR archive](https://archives.ismir.net) | Every ISMIR paper since 2000, free PDF |
| [ISMIR 2023 list](https://github.com/yamathcy/ISMIR-2023-Papers) | Curated with links |

---

*Generated by `setup_audio_hacking.py`*
