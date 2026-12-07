# Data sources

Large datasets are **not stored in this repository** (GitHub limits files to 100 MB, and
datasets bloat the history). Each notebook that needs one downloads it on first run and
skips the download when the data is already there. All paths are relative to the notebook.

## Downloaded automatically

| Dataset | Size | Used in | Source |
|---|---|---|---|
| `recipes.csv` | 64 MB | `IBM_data_science/01_preparation/1.1`, `1.2` (`1.3` reads the URL directly) | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0103EN-SkillsNetwork/labs/Module%202/recipes.csv) |
| `Human_Activity_Recognition_Using_Smartphones_Data.csv` | 67 MB | `IBM_machine_learning/03_classification/3.1`, `3.7_01`, `3.7_02` (`4.08`, `4.11` read the URL directly) | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-ML241EN-SkillsNetwork/labs/datasets/Human_Activity_Recognition_Using_Smartphones_Data.csv) |
| `digits.csv` | 73 MB | `IBM_machine_learning/05_deep_learning/5.02` (`5.01` reads the URL directly) | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML311-Coursera/labs/Module1/L1/data/digits.csv) |
| `flower_photos/` | 218 MB | `IBM_machine_learning/05_deep_learning/5.11`, `5.15` (`5.07`, `5.13` use `keras.utils.get_file`) | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML311-Coursera/datasets/flower_photos.tgz) (TensorFlow flowers dataset) |
| `face_data/` | 126 MB | `IBM_machine_learning/05_deep_learning/5.25` | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML311-Coursera/labs/Module5/L2/face_data.zip) |
| `o-vs-r-split/` | 66 MB | `IBM_machine_learning/05_deep_learning/5.17` | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML311-Coursera/datasets/o-vs-r-split.tar.gz) |
| `o-vs-r-split/` (1,200-image subset) | 11 MB | `IBM_AI_engineering/02_keras_advanced/proj2_classify_waste_products` | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/kd6057VPpABQ2FqCbgu9YQ/o-vs-r-split-reduced-1200.zip) |
| `img/` | small | `IBM_AI_engineering/03_pytorch/05_datasets_transforms` | [IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DL0110EN-SkillsNetwork/labs/Week1/data/img.tar.gz) |
| MNIST, FashionMNIST | ~60 MB each | `IBM_AI_engineering/03_pytorch`, `04_pytorch_DNN` | `torchvision.datasets` (`download=True`) |
| `Positive_tensors/`, `Negative_tensors/` | 2.5 GB + 2.0 GB | `IBM_AI_engineering/05_AI_capstone/04_resnet18_pytorch` | IBM Cognitive Class: [positive](https://s3-api.us-geo.objectstorage.softlayer.net/cf-courses-data/CognitiveClass/DL0321EN/data/images/Positive_tensors.zip), [negative](https://s3-api.us-geo.objectstorage.softlayer.net/cf-courses-data/CognitiveClass/DL0321EN/data/images/Negative_tensors.zip) |
| `mnist.pkl.gz` | 17 MB | `FK7068_ML_phys/lecture added material/lecture5_material/a_simple_neural_network` | M. Nielsen, *Neural Networks and Deep Learning* ([mirror](https://raw.githubusercontent.com/MichalDanielDobrzanski/DeepLearningPython/master/mnist.pkl.gz)) |
| `HIGGS.csv.gz` | 2.6 GB zip | `FK7068_ML_phys/Project 1 Higgs/Higgs` | [UCI ML Repository #280](https://archive.ics.uci.edu/dataset/280/higgs): Whiteson, D. (2014), doi:10.24432/C5V312 |
| `SUSY.csv.gz` | 880 MB zip | `FK7068_ML_phys/lecture added material/lecture6_material/SUSY_exercise` | [UCI ML Repository #279](https://archive.ics.uci.edu/dataset/279/susy): Whiteson, D. (2014), doi:10.24432/C54606 |

The IBM Skills Network links are course-hosted and could disappear in the future.

## Not publicly available

These came with the FK7068 course (Stockholm University) or the project supervisor and
have no public download link. The notebooks that use them will not run without them.

| Data | Used in |
|---|---|
| `schroedinger_training_500000_dat_general_pot.npz` (774 MB) | `lecture5_material/learn_1d_schroedinger` (the notebook contains a generator for a similar dataset) |
| `ekg_time_series_data.npz` | `lecture10_material`, `lecture11_material` anomaly-detection exercises |
| `farsi_test.npz` | `lecture8_material/siamese_network/twin_network` |
| `Project 2 CASA/CASA/data/*.npy`, `eLARS05_D_2.ms` | `Project 2 CASA` (radio-astronomy measurement set and derived arrays) |

## Generated, not data

Trained models (`*.keras`, `*.h5`, `*.pth`) and Keras Tuner checkpoints are produced by
running the notebooks and are not tracked either.
