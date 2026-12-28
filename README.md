# skeleton-identity-vs-emotion
 
Does removing performer identity change emotion recognition from skeleton data?
 
This is a small preliminary study on the [Kinematic Dataset of Actors Expressing Emotions](https://physionet.org/content/kinematic-actors-emotions/) (22 actors, 7 emotions).
We train traditional ML (LR, RF) and ST-GCN models, compare random and leave-performer-out splits, and apply eight skeleton normalizations to see how much identity they remove.
Gender is used as a stand in for two groups, as practice before working with DIEM-A.
 
**Report:** [preliminary_experiment.pdf](https://drive.google.com/file/d/12aFp30sObOFBz5A-taxOPxfWeiTQCHt5/view?usp=sharing)
 
## Main findings
 
- Raw skeletons identify actors far above chance (re-ID macro-F1 0.57 vs. 0.045).
- Sequence-level normalization lowers re-ID to about 0.34, while emotion macro-F1 changes little.
- The female–male gap shrinks on average after normalization, but it is not significant with 22 actors.
 
## Data
 
The dataset is not included in this repository.
Request access on [PhysioNet](https://physionet.org/content/kinematic-actors-emotions/) and sign its data use agreement. Re-identification here only predicts anonymous actor IDs to measure identity leakage. It does not identify any real person.
 

## AI declaration
Generative AI was used to help write code that imports and adapts existing repositories, such as the DIEM-A code of [Nishida and Ishiguro](https://github.com/nawta/diema-challenge). No new methods were implemented by AI alone. The author reviewed and refactored all code before running the experiments.


## Citation
 
Zhang, M. et al. Kinematic dataset of actors expressing emotions. *Scientific Data* 7, 292 (2020).
 
