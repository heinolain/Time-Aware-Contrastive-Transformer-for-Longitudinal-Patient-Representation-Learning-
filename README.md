# Time-Aware-Contrastive-Transformer-for-Longitudinal-Patient-Representation-Learning-
Time-aware transformer model implementations for learning patient representations in fully self-supervised manner.

# Prequisites 
Python

# Expected dataset
The algorithm expects a preprocessed dataset (data.csv), where numerical values are min-max scaled and split into train, val and test sets (train_data.csv, val_data.csv, and test_data.csv, respectively). 

Expected columns:
- age_at_diagnosis (scalar)
- gender (str)
- cancer_diagnosis (str)
- cancer_stratification (str)
- time_0 (timestamp)
- event_category (list): values are assumed to be from {'BMI', 'Diagnosis', 'Laboratory', 'Medication', 'Procedure'}
- event_name (list of strs)
- event_value (list of floats)
- event_time (list of Timestamps)
- ignore_valaug (list of False/True): Mask to indicate which event values will be augmented.

Columns event_category, event_name, event_time, event_value, and ignore_valaug are assumed to be lists with exactly same order, i:th value in each list corresponding to the same observed event. The lists are assumed to be ordered from time 0 until last observed event. 

# Structure
1. Data folder is assumed to contain following files: data.csv, train_data.csv, val_data.csv, and test_data.csv. Preprocessed datasets will be saved to this folder.
2. Modules folder contains creating vocabularities, preparing data for augmentation, data augmentation, pretraining submodules, and training the models.
3. Trained_models will contain the trained models and their metrics (training and validation loss)
4. Trained_submodules will contain pre-trained submodules for diagnosis and medication embedding.
5. Vocabularities will contain created vocabularities.

# Usage
1. Create environement with required libraries
2. Run Run_workflow.py

# Output files
- 

# Citation
If you use this code, please cite:

[tba]
