# Named Entity Recognition (NER) System

## Project Overview

This project demonstrates Named Entity Recognition (NER) using the spaCy NLP library.

The system extracts and classifies named entities from text into categories such as:

- PERSON
- ORG (Organization)
- GPE (Geopolitical Entity / Location)
- FAC (Facility)

The project also demonstrates custom entity labeling for domain-specific entities.

---

## Objective

Convert unstructured text into structured information by identifying important entities.

Examples:

- Who? → PERSON
- Organization? → ORG
- Location? → GPE
- Facility? → FAC

---

## Technologies Used

- Python
- spaCy
- displaCy
- Jupyter Notebook

---

## Installation

Install dependencies:

```bash
pip install spacy
```

Download spaCy English model:

```bash
python -m spacy download en_core_web_sm
```

---

## Experiments Performed

### Example 1

Input:

Elon Musk is the CEO of Tesla.
He was born in South Africa and now works in the United States.

Detected Entities:

- Elon Musk → PERSON
- Tesla → NORP
- South Africa → GPE
- United States → GPE

---

### Example 2

Input:

Sundar Pichai is the CEO of Google.
Google is headquartered in Mountain View, California.
Pichai studied at IIT Kharagpur in India.

Detected Entities:

- Sundar Pichai → PERSON
- Google → ORG
- Mountain View → GPE
- California → GPE
- IIT Kharagpur → FAC
- India → GPE

---

## Visualization

Entity visualization was performed using spaCy's displaCy renderer.

The detected entities are highlighted with different colors according to their labels.

---

## Custom Entities

Additional custom labels were demonstrated:

| Entity | Label |
|----------|----------|
| iPhone 16 Pro | PRODUCT |
| Samsung Galaxy S25 | PRODUCT |
| Diabetes | DISEASE |
| COVID-19 | DISEASE |

---

## Learning Outcomes

- Understanding Named Entity Recognition
- Working with pre-trained spaCy models
- Extracting structured information from text
- Visualizing entities with displaCy
- Creating custom entity categories

---

## Conclusion

The project successfully identified people, organizations, locations, and facilities from unstructured text. Named Entity Recognition helps transform raw text into machine-readable structured information for further analysis and automation.