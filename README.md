# EM²LDL: A Multilingual Speech Corpus for Mixed Emotion Recognition through Label Distribution Learning

This study introduces EM²LDL, a novel multilingual speech corpus designed to advance mixed emotion recognition through label distribution learning. Addressing the limitations of predominantly monolingual and single-label emotion corpora that restrict linguistic diversity, are unable to model mixed emotions, and lack ecological validity, EM²LDL comprises expressive utterances in English, Mandarin, and Cantonese, capturing the intra-utterance code-switching prevalent in multilingual regions like Hong Kong and Macao. The corpus integrates spontaneous emotional expressions from online platforms, annotated with fine-grained emotion distributions across 32 categories. Experimental baselines using self-supervised learning models demonstrate robust performance in speaker-independent gender-, age-, and personality-based evaluations, with HuBERT-large-EN achieving optimal results. By incorporating linguistic diversity and ecological validity, EM²LDL enables the exploration of complex emotional dynamics in multilingual settings. This work provides a versatile testbed for developing adaptive, empathetic systems for applications in affective computing, including mental health monitoring and cross-cultural communication.

## Licensing & Tiered Data Release

To balance open scientific reproducibility with legal, ethical, and privacy-governance standards, the **EM²LDL** benchmark adopts a **tiered release model** that separates author-generated research artifacts from raw audio recordings:

### 1. Publicly Open Assets (GitHub)
* **Code (`MIT License`):** All baseline training, evaluation, and data-processing scripts in this repository are released under the [MIT License](https://opensource.org/licenses/MIT).
* **Annotations & Metadata (`CC BY-NC 4.0`):** The 32-way emotion label distributions, anonymized multi-rater annotation matrices, language-boundary timestamps, standardized benchmark partitions, and pre-extracted acoustic features are released under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

### 2. Controlled Audio Access (Non-Commercial Academic DUA)
Raw audio waveforms are **not** publicly redistributed on GitHub. Access to the de-identified, short-segment audio files (3,998 utterances) is restricted to verified academic and non-commercial researchers upon execution of a binding **Data Use Agreement (DUA)**.

#### How to Request Audio Access
1. **Download and Review the DUA:** Download the `DUA_Template.pdf` from this repository (or request a copy via email).
2. **Complete and Sign:** Fill in your name, academic affiliation, institutional title, and intended research purpose, and sign the agreement (a faculty supervisor's signature is required for students).
3. **Submit via Institutional Email:** Send the signed DUA from your **official academic or institutional email address** (personal email domains such as Gmail/QQ/163 will not be processed) to:
   * **Contact Email:** `xfli@cityu.edu.mo`
   * **Email Subject:** `[EM2LDL Audio Access Request] <Your Name> - <Your Institution>`
4. **Verification & Delivery:** Upon verification of academic status and signed DUA, a private, time-limited download link for the de-identified audio segments will be provided.

#### Key DUA Restrictions
By signing the DUA, recipients strictly agree to:
* Use the audio data **solely for non-commercial academic research** in affective computing and speech processing.
* **Not redistribute, republish, or share** the audio files with any third party or upload them to public repositories.
* **Not attempt speaker re-identification**, cross-platform linkage, biometric profiling, or voice cloning/synthesis of any speaker in the corpus.

---

## Ethical Oversight & Takedown / Opt-Out Policy

All source audio segments in EM²LDL were derived exclusively from publicly accessible online media strictly for non-commercial academic research, with all visual frames, source URLs, titles, platform IDs, and user handles removed. Human perceptual annotations were collected from 20 consenting adult volunteers in accordance with institutional ethical guidelines and the Declaration of Helsinki.

We respect the privacy, copyright, and performer rights of all individuals and content creators. If you are a speaker, content creator, or rightsholder and wish to request the removal of any specific segment(s) from the EM²LDL corpus, please contact us:

* **Takedown / Opt-Out Email:** `xfli@cityu.edu.mo`
* **Email Subject:** `[EM2LDL Takedown Request]`
* **Required Information:** Please provide the relevant utterance ID(s) or a brief description sufficient to locate the segment(s).

Upon receiving a valid request, we will promptly and permanently remove the corresponding segment(s) from our controlled distribution archive and update the corpus release records accordingly.


# About the EM²LDL Corpus
The EM²LDL corpus contains a total of 3,998 audio utterances, amounting to 14,540.08 seconds of speech (approximately 4.04 hours). The average duration per utterance is 3.64 seconds, reflecting the concise yet emotionally expressive nature of the collected segments. The corpus captures intra-utterance code-switching across three language pairs: Cantonese-English (CE), Mandarin-English (ME), and Mandarin-Cantonese (MC). 

Each utterance in the EM²LDL corpus is annotated with a probability distribution over 32 emotion categories derived from 20-rater annotations based on Plutchik’s Emotion Wheel. On average, each utterance is associated with 9.25 emotion labels (standard deviation: 1.65), with a maximum of 16 and a minimum of 4 labels, reflecting the complexity of mixed emotional states.
![MacauDB Overview](https://github.com/xingfengli/EM2LDL/blob/main/figs/githubMacauDB.png)

# Citation
@misc{li2025em2ldlmultilingualspeechcorpus,

      title={EM2LDL: A Multilingual Speech Corpus for Mixed Emotion Recognition through Label Distribution Learning}, 
      
      author={Xingfeng Li and Xiaohan Shi and Junjie Li and Yongwei Li and Masashi Unoki and Tomoki Toda and Masato Akagi},
      
      year={2025},
      
      eprint={2511.20106},
      
      archivePrefix={arXiv},
      
      primaryClass={cs.CL},
      
      url={https://arxiv.org/abs/2511.20106}, 
}
# Access to the EM²LDL Corpus
Please download the User License Agreement (LA.pdf), complete the agreement and return it to Dr. Xingfeng Li, xfli@cityu.edu.mo. Once the signed agreement is received and approved, you will receive instructions to download the database.
