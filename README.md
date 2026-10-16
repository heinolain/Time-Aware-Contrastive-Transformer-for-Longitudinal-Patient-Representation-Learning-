# Time-Aware-Contrastive-Transformer-for-Longitudinal-Patient-Representation-Learning-
Time-aware transformer model implementations for learning patient representations in fully self-supervised manner.

# Prequisites 
See Environment.yml file

# Expected dataset
The algorithm expects a preprocessed dataset (data.csv), where numerical values are min-max scaled and split into train, val and test sets (train_data.csv, val_data.csv, and test_data.csv, respectively). 

Expected columns:
- age_at_diagnosis (scalar)
- gender (str)
- cancer_diagnosis (str)
- cancer_stratification (str)
- time_0 (timestamp)
- dead (binary): indicates if patient died
- time_to_event (float): indicates the time to event (death/censoring)
- n_events (float): number of events for a patient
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
- Vocabularities/event_category_vocab.json: vocabularity for event categories
- Vocabularities/event_name_vocab.json: vocabularity for event names
- Vocabularities/cancer_to_index.json: vocabularity for cancer diagnoses
- Vocabularities/cancer_stratification_to_index.json: vocabularity for cancer stratifications
- Vocabularities/gender_to_index.json: vocabularity for genders
- Vocabularities/icd10_codes.json: triplet of ICD-10 (diagnoses)
- Vocabularities/comorbidities.json: list of diagnoses
- Vocabularities/medications.json: list of medications
- Vocabularities/laboratory_tests.json: list of laboratory tests
- Vocabularities/procedures.json: list of procedures
<br>
<br>

- Data/{dataset}_data_readytoaugment.pkl: dictionary for augmentation
- Data/{dataset}_data_augmented.pkl: augmented dictionary for training TACT and TACT without hierarchy
- Data/{dataset}_data_masked.pkl: masked dictionary for training clinicalTAAT
<br>
<br>

- Trained_submodules/submodule_medication_pretrained.pth: pre-trained submodule for medications
- Trained_submodules/submodule_diagnosis_pretrained.pth: pre-trained submodule for diagnoses
<br>
<br>

- Trained_models/bestmodel_{modeltype}.pth: model from the best epoch
- Trained_models/metrics_bestmodel_{modeltype}.csv: metrics of the best epoch
- Trained_models/patient_representations_TACT_without_pretraining.pkl: patient representations of trained TACT without pretraining model
- Trained_models/patient_representations_ClinicalTAAT.pkl: patient representations of trained ClinicalTAAT model
- Trained_models/patient_representations_TACT.pkl: patient representations of trained TACT model
<br>
<br>

- Results/Event_metrics_{model_type}.csv: event embedding metrics
- Results/Event_class_metrics_{model_type}.csv: event embedding metrics for each category
- Results/Patient_metrics_{model_type}.csv: patient level metrics
 Results/Hierarchical_analysis_{t}.svg"): visualization of hierarchical clustering of diagnosis and medication name embeddings
- Results/Results_{model_type}.svg"): results of embedded category similarities, combined embedding umap and latent space and cosine similarities between the original-augmented pairs and non-pairs
- Results/Clustering_results.csv: statistics of identified clusters
- Results/Clustering_results.svg: visualization of clustering results



# Citation
If you use this code, please cite:

[tba]
