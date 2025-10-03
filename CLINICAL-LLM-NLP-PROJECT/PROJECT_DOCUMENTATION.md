# Clinical LLM NLP Annotation Suite


## 1. Introduction

This project demonstrates a complete clinical NLP pipeline using synthetic data. The dataset was generated with the help of large language models (LLMs), manually annotated for multiple NLP tasks, and evaluated using rubric-based quality assessments within Label Studio.

The project is designed as a comprehensive portfolio sample, highlighting capabilities in data generation, annotation, configuration, quality control, and task design for real-world clinical NLP workflows.

---

## 2. Synthetic Data Generation

### Data Source

Synthetic clinical notes were generated using **ChatGPT (GPT-4)**. Each note contains approximately 250 words and is designed to simulate realistic clinical narratives with relevant medical terminology and structure.

### Generation Prompt

The following prompt was used to generate the clinical notes:

> *“Generate 15 synthetic clinical notes in JSON format. Each note should be approximately 250 words long and include diverse clinical contexts. Make sure each note includes annotations for the following entity types: `Symptom`, `Diagnosis`, `Medication`, `Test`, and `Procedure`. The output should be structured so that each clinical note is a JSON object with a unique ID and a 'text' field containing the note.”*

Notes were not post-processed or filtered, as this project is intended to simulate a practical portfolio workflow, including realistic challenges such as noise or imperfect data generation.

---

## 3. Annotation Design

All annotation was performed manually using **Label Studio v1.11.0**.

### 3.1 Named Entity Recognition (NER)

Annotated entity types:

- `Symptom`
- `Diagnosis`
- `Test`
- `Procedure`
- `Medication`

### 3.2 Relation Extraction (RE)

Relation type:

- `treats` — links a `Medication` to a `Diagnosis`

> The `treats` relation was selected as a focused clinical link type to keep the project manageable while demonstrating relation annotation. Including too many relation types would increase complexity without adding proportional value in a small sample project.

---

## 4. QA Task Design

### QA Generation

- QA pairs were generated using ChatGPT based on the same synthetic clinical notes.  
- ChatGPT generated the **questions** in JSON format, while the **answers** were manually annotated by highlighting answer spans in Label Studio.

### QA Annotation

- QA pairs were imported into Label Studio.
- Annotator manually highlighted **answer spans** from the clinical note, based on the question shown in the interface.
- Existing NER labels were visible in the side regions panel but were not annotated directly for QA.

---

## 5. Label Studio Configuration

### XML Configuration

- All labeling interfaces (NER+RE, QA, and rubric evaluation) were configured using custom XML configs.
- Initial XML configs were created manually. Final, clean versions were generated with help from **DeepSeek**, after early manual iterations introduced structural issues.

### Integrated Rubric Evaluation

- The rubric configuration XML was embedded directly into the labeling interface, enabling reviewers to evaluate annotations within the same interface.  
- However, the QA task annotations and their rubric-based evaluations were performed as **separate projects**.  
- QA annotation was completed first, and the evaluation using the rubric was conducted afterwards, with results saved independently.


---

## 6. Rubric-Based Evaluation

### NER + RE Evaluation

- Conducted via embedded rubric in the labeling interface
- Evaluation Criteria:
  - **Accuracy:** Are entities and relations correct?
  - **Consistency:** Are annotation guidelines followed?

- Rating Scale: **1–5**

### QA Task Evaluation

- Conducted in Label Studio with binary rubric (Yes/No) per example
- Evaluation Criteria:
  - **Completeness** – Does the answer fully cover the question?
  - **Accuracy** – Is the answer factually correct?
  - **Relevance** – Is the answer specific to the question?

### Performed By:

All annotations and evaluations were done by the project creator as part of a solo portfolio project.

---

## 7. Optional Model Integration Attempt

- Attempted to connect Label Studio with an ML backend for pre-annotation.
- Successfully set up the backend for model-based annotation. However, initial connection issues with Label Studio authentication were encountered. After upgrading the system, some progress was made, but connection problems persisted, preventing full implementation of model-assisted annotation.

- If used in a professional setting with remote teams or better infrastructure, model-assisted annotation would be feasible.

---

## 8. Project Folder Structure

CLINICAL-LLM-NLP-PROJECT/
├── data/                  # Raw synthetic clinical notes
├── ner_relation_task/     # NER + Relation Extraction annotations, configs, evaluations
├── qa_task/               # QA data, annotations, configs, evaluations
├── rubric_configs/        # Evaluation rubric configuration files (XML)
├── LICENSE/               # Licensing information for the project
├── README.md              # Project summary and structure
└── PROJECT_DOCUMENTATION.md  # Full technical documentation (this file)


---

## 9. Tools Used

- **ChatGPT (GPT-4):** For synthetic note and QA generation
- **Label Studio (v1.21.0):** For annotation and evaluation
- **DeepSeek (LLM):** For validating and cleaning XML configurations

---

## 10. Licensing and Ethics

- All data in this project is **100% synthetic**, generated using ChatGPT.
- No real patient data was used or included.
- The project may be shared publicly and used for demonstration or portfolio purposes.
- If released, the dataset would be made available under an open-source license (e.g., MIT or CC BY-NC 4.0).

---

## 11. Future Work

- Expand dataset with more synthetic clinical notes
- Add more relation types (e.g., `causes`, `prevents`)
- Explore temporal or negation detection tasks
- Fine-tune clinical NLP models using annotated data
- Deploy models via a web demo or interactive UI

---

## 12. Contact

**[Azka Maryam]**  
📧 Email: [azkamaryam0806@gmail.com]  
🔗 GitHub: [https://github.com/azka-maryam/clinical-llm-nlp-annotation-suite](https://github.com/azka-maryam/clinical-llm-nlp-annotation-suite)
🔗 LinkedIn Profile: [Azka Maryam](https://www.linkedin.com/in/azka-maryam-55582b26a)

