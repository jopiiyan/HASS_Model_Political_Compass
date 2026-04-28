# Beyond the Compass: Evaluating the Limits of Western Ideological Models in Explaining Singapore's Political System

## About

This project explores whether a machine learning model trained on Western political manifesto data can meaningfully classify Singapore's political rhetoric on the Political Compass. We treat the model as an "uninformed observer" that only understands Western politics, and examine what happens when it encounters a non-Western political system.

We trained two regression models (one for the economic x-axis, one for the social y-axis) using 495 manifesto bullet points from 14 political parties across the United States and Norway. We then applied these models to 71 Singapore manifesto bullet points to see where the model would place them.

## Key Findings

- Both models correctly identified ideological direction for Western parties but compressed predictions toward the centre, especially for parties at the extremes
- The same Singapore manifesto text produced different political placements depending on the text processing method used: TF-IDF placed Singapore at (1.90, -0.20) while sentence embeddings placed it at (4.89, -0.52)
- The embeddings model produced predictions far outside the standard compass boundaries, indicating that Singapore's political vocabulary does not map onto Western ideological categories
- Technical design choices (text representation method, evaluation methodology, calibration approach) significantly shaped the political output, raising concerns about the perceived objectivity of AI-driven political analysis

## Tools and Methods

- Python, Jupyter Notebook (VS Code)
- pandas for data handling
- scikit-learn for Ridge regression models
- Hugging Face transformers (all-MiniLM-L6-v2) for sentence embeddings
- TF-IDF for word-frequency-based text representation
- matplotlib for Political Compass visualisation

## Project Structure

```
political-compass/
├── data/
│   ├── manifesto_list.xlsx          # Western manifesto data with coordinates
│   └── results_input_dataset.xlsx   # Singapore manifesto data
├── notebooks/
│   └── political_compass_v2.ipynb   # Main notebook with full pipeline
└── README.md
```

## Course Context

This project was completed as part of a Digital Humanities course. It sits at the intersection of computational methods and political theory, drawing on scholarship from Chakrabarty (2000), Inglehart and Welzel (2005), Lijphart (2012), and Lipset (1960) to argue that Western-derived political frameworks risk distorting non-Western political realities when applied without contextual adaptation.
