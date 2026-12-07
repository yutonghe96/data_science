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
have no public download link. The notebooks that use them will not run without them;
my private copies are listed under [Private backup on Google Drive](#private-backup-on-google-drive).

| Data | Used in |
|---|---|
| `schroedinger_training_500000_dat_general_pot.npz` (774 MB) | `lecture5_material/learn_1d_schroedinger` (the notebook contains a generator for a similar dataset) |
| `ekg_time_series_data.npz` | `lecture10_material`, `lecture11_material` anomaly-detection exercises |
| `farsi_test.npz` | `lecture8_material/siamese_network/twin_network` |
| `Project 2 CASA/CASA/data/*.npy`, `eLARS05_D_2.ms` | `Project 2 CASA` (radio-astronomy measurement set and derived arrays) |

## Generated, not data

Trained models (`*.keras`, `*.h5`, `*.pth`) and Keras Tuner checkpoints are produced by
running the notebooks and are not tracked either.

## Private backup on Google Drive

Every file above, and everything else this repository keeps out of git, is backed up in
[data_science_files/](https://drive.google.com/drive/folders/1oBqFySaW10_WU-yd-us1N6xNuHkG4Fvh) on my Google Drive, with the same folder layout as this repo.
The links are private: they open only for me (request access if you need a file).
Folders of many small files are packed as `.tar`, and the two large CSVs as `.csv.gz`, to
keep the upload fast; the third column says how to restore each one into place.

**Course data with no public source**

| Drive | Size | Restore into | How |
|---|---|---|---|
| [data/](https://drive.google.com/drive/folders/1z4ls6xmWygPGUUj9XxU-d-jNCAykP87q) | 3.6 GB | `FK7068_ML_phys/Project 2 CASA/CASA/data/` | copy folder |
| [eLARS05_D_2.ms.tar](https://drive.google.com/file/d/1OOiLoc_mk5Y8A4GU94JR-i8ezaOdFznG/view) | 2.1 GB | `FK7068_ML_phys/Project 2 CASA/CASA/` | `tar -xf` |
| [schroedinger_training_500000_dat_general_pot.npz](https://drive.google.com/file/d/1VxTkuH7oUc8Ej-ix8Yd61RaB3Jsx8NDh/view) | 812 MB | `FK7068_ML_phys/lecture added material/lecture5_material/` | copy |
| [ekg_time_series_data.npz](https://drive.google.com/file/d/1DNy_tdq-qzfDzWaTW6VlaZnPJQO9-jhw/view) | 25 MB | `lecture10_material/` and `lecture11_material/` `anomaly_detection_exercise/` | copy (same file in both) |
| [farsi_test.npz](https://drive.google.com/file/d/1fej_mnx4_qGCZMIwagz6KS_HwvCqX3uv/view) | 64 MB | `FK7068_ML_phys/lecture added material/lecture8_material/siamese_network/` | copy |

**Public datasets (also downloaded automatically, see above)**

| Drive | Size | Restore into | How |
|---|---|---|---|
| [HIGGS.csv.gz](https://drive.google.com/file/d/18AjiDJIM2Eyw_JcrTm6f21NhZeE-T7xI/view) | 1.5 GB | `FK7068_ML_phys/Project 1 Higgs/` | `gunzip` |
| [SUSY.csv.gz](https://drive.google.com/file/d/1MraJfxVPPmz6GapaHjdcXXsieEpbm_QY/view) | 934 MB | `FK7068_ML_phys/lecture added material/lecture6_material/SUSY_exercise/data/` | `gunzip` |
| [mnist.pkl.gz](https://drive.google.com/file/d/1Z3Yhw4uqSBTQLumXRnoi37ozBNC5ofYb/view) | 17 MB | `FK7068_ML_phys/lecture added material/lecture5_material/` | copy |
| [recipes.csv](https://drive.google.com/file/d/1M_5SWXNtyL_4iYQfLiIWRa52p4KQJuz8/view) | 68 MB | `IBM_data_science/data/` | copy |
| [Human_Activity_Recognition_Using_Smartphones_Data.csv](https://drive.google.com/file/d/1E0QNjPi0kL8aQWO0vi6VBD92-ZF9uPvb/view) | 71 MB | `IBM_machine_learning/data/` | copy |
| [digits.csv](https://drive.google.com/file/d/1EFd9j2JPJ8juL9qesphDjg7Vf00BGZdE/view) | 77 MB | `IBM_machine_learning/05_deep_learning/` | copy |
| [flower_photos.tar](https://drive.google.com/file/d/1wwdCX_sTkZ1n0Opt0-1kcT2I7tE6v4Ud/view) | 236 MB | `IBM_machine_learning/05_deep_learning/` | `tar -xf` |
| [face_data.tar](https://drive.google.com/file/d/1m5YsI-GHKTymj2uTkwHkGPTZj9A4-oL0/view) | 138 MB | `IBM_machine_learning/05_deep_learning/` | `tar -xf` |
| [o-vs-r-split.tar](https://drive.google.com/file/d/1m7Ycj1D2nOsJ9NqlqrqflTJf3Ztv3UMA/view) | 77 MB | `IBM_machine_learning/05_deep_learning/` | `tar -xf` |
| [o-vs-r-split.tar](https://drive.google.com/file/d/1ZUzHoyTY6_g8gK74vnoPO8JeSnr-3k5O/view) | 12 MB | `IBM_AI_engineering/02_keras_advanced/` | `tar -xf` |
| [img.tar.gz](https://drive.google.com/file/d/1qcn0E2UZlklMsWRnu_VR3mjQvw2rH1WV/view) | 50 KB | `IBM_AI_engineering/03_pytorch/` | copy |
| [MNIST/](https://drive.google.com/drive/folders/1Zp-j1SxHWHzMIuUzp7jsxZapcpmSBs6C) | 67 MB | `IBM_AI_engineering/03_pytorch/data/MNIST/` | copy folder |
| [FashionMNIST/](https://drive.google.com/drive/folders/1XAm0Urvm_z1nOsT37qoL0BWgwBYyfs-5) | 86 MB | `IBM_AI_engineering/04_pytorch_DNN/.fashion/data/FashionMNIST/` | copy folder |
| [Positive_tensors.zip](https://drive.google.com/file/d/16SGfZHAGEetBjgueYWDcMrKHI0lNdchs/view) | 2.6 GB | `IBM_AI_engineering/05_AI_capstone/` | copy |
| [Negative_tensors.zip](https://drive.google.com/file/d/1nANpKhrmNazpFUtKhEJPnWcqMmithloc/view) | 2.1 GB | `IBM_AI_engineering/05_AI_capstone/` | copy |

**Course material (third-party, kept out of the public repo)**

| Drive | Size | Restore into | How |
|---|---|---|---|
| [Lecture Slides/](https://drive.google.com/drive/folders/1KWsqZijxcV8Nrh5OuFNdTOIMqFVZa8Dz) | 44 MB | `FK7068_ML_phys/Lecture Slides/` | copy folder |
| [Exam/](https://drive.google.com/drive/folders/1oBxZK6N9oB-W_v1YPnutY71uUiejfDVZ) | 2 MB | `FK7068_ML_phys/Exam/` | copy folder |
| [Course Information/](https://drive.google.com/drive/folders/1ugBSzI8XgmKw96Hkp4Hqc0wnHGc-r0AV) | 3 MB | `FK7068_ML_phys/Course Information/` | copy folder |
| [Literature/](https://drive.google.com/drive/folders/116y1esd5roJKmFpCK8Axig1qyj4_Op_x) | 55 MB | `FK7068_ML_phys/Project 2 CASA/Literature/` | copy folder |
| [understanding-machine-learning-theory-algorithms.pdf](https://drive.google.com/file/d/1oW4ZXwQUthPMaRBUnAha_0kUuAgj56vW/view) | 3 MB | `FK7068_ML_phys/` | copy |
| [MLbookSol.pdf](https://drive.google.com/file/d/1PZ7UoBGsckeC2XIIVKzEDhzZrM9W0fZl/view) | 556 KB | `FK7068_ML_phys/` | copy |

**Generated by the notebooks (trained models, tuner checkpoints, executed notebook)**

| Drive | Size | Restore into | How |
|---|---|---|---|
| [O_R_tlearn_image_augm_cnn_vgg16.h5.keras](https://drive.google.com/file/d/19Gr8NJBJSQWD6o7CubQJ6LDxQF_8IHfC/view) | 95 MB | `IBM_machine_learning/05_deep_learning/` | copy |
| [O_R_tlearn_image_augm_fine_tune_vgg16.h5.keras](https://drive.google.com/file/d/1SO5vxd3xoKViegLh9Elwbg4ax_EQ-cv5/view) | 147 MB | `IBM_machine_learning/05_deep_learning/` | copy |
| [O_R_tlearn_vgg16.keras](https://drive.google.com/file/d/1H25twIX9DrSSyluRNCAOBXq-cnM6DBrO/view) | 95 MB | `IBM_AI_engineering/02_keras_advanced/` | copy |
| [O_R_tlearn_fine_tune_vgg16.keras](https://drive.google.com/file/d/11sGXvqcX1vHaNjjm9mPyNs5Mw4FUNUuC/view) | 104 MB | `IBM_AI_engineering/02_keras_advanced/` | copy |
| [my_dir/](https://drive.google.com/drive/folders/1j80a9CE7arLwzlqanousn6ZF51CQ7Pw2) | 20 MB | `IBM_AI_engineering/02_keras_advanced/my_dir/` | copy folder |
| [tuner_results/](https://drive.google.com/drive/folders/1Pu2zpC0bDyCv_Ala7uVawuBcIfmiHpEY) | 974 KB | `IBM_AI_engineering/02_keras_advanced/tuner_results/` | copy folder |
| [logistic_regression_model.pth](https://drive.google.com/file/d/1wwp8yfPMAB7kL5HLogIa4YF6kJgampF6/view) | 2 KB | `IBM_AI_engineering/03_pytorch/` | copy |
| [8.8_plotly_with_outputs.ipynb](https://drive.google.com/file/d/1xVy7pyFkuwfGGmkX61ZkJiR3h91FNDmF/view) | 155 MB | `IBM_data_science/08_data_visualization/` | copy |
