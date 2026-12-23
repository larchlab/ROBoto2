# Roboto2

This repo contains data and code for the Roboto2 project.

Paper: https://aclanthology.org/2025.emnlp-demos.2/

> [!NOTE]
Due to an issue with our exporting scripts, the dataset is missing the full 276 ROBoto2 samples from our paper. It contains 203 samples. We are working on a fix. The full 245 manual assessments LLMs were evaluated on are availiable



## Structure
Contents: 
- dataset/:
    - Contains the ROBoto2 dataset, along with an Python notebook with example code for how to use it
- api/:
    - Contains the code for the API
    - roboto2/:
        - Main source code for the API as well as the Dockerfiles
        - test/:
            - Contains the code for testing the ROB-2 API
- client/:
    - Contains the code for the React frontend

## Dataset
> [!NOTE]
For assessments in the roboto2_assessment column, some signaling questions have a qa-na value. This field (question + answer not applicable) was used by annotators when the website displayed a signaling question that wasnt meant to be displayed. It can be dropped/ignored.

| Column | Type per cell | Example serialized form |
|---|---|---|
| `paper_id` | string | `"29054"` |
| `paper_parse` | JSON object (dict) or `null` | `{"title": "...", "abstract": "...", "pdf_parse": {...}}` or `null` |
| `manual_assessment` | JSON array of objects | `[{...}, {...}]` or `[]` |
| `roboto2_assessment` | JSON array of objects | `[{...}, {...}]` or `[]` |

## API

### Running the API via Docker

```bash
docker build -t roboto2/rob-api .
docker run --env-file .env -p 8000:8000 roboto2/rob-api
```

## Setup
Windows:
```sh
# Step 1: Create a virtualenv called '.venv'
py -3.11 -m venv .venv

# Step 2: Activate the virtualenv 
.venv\Scripts\Activate.ps1 # windows
.... # linux/MacOS

# Step 3: Upgrade pip
python -m pip install --upgrade pip

# Step 4: Install the requirements from requirements.txt
pip install -r requirements.txt
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_md-0.5.4.tar.gz
```

Linux/MacOS:
```sh
# Step 1: Create a virtualenv called '.venv'
python3.11 -m venv .venv

# Step 2: Activate the virtualenv
source .venv/bin/activate

# Step 3: Upgrade pip
python -m pip install --upgrade pip

# Step 4: Install the requirements from requirements.txt
pip install -r requirements.txt
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_md-0.5.4.tar.gz
```

## Frontend

Prior to running the frontend, you must have the API running. See the API section above for more information.

```bash
cd client
npm ci # Does a clean install of the dependencies that are explicitly listed in package.json
npm run dev # Opens a browser window to http://localhost:5173/
```

## License

- **Code:** The original software in this repository, including the API,
  frontend, and example notebooks, is licensed under the
  [MIT License](LICENSE).
- **Dataset:** The original annotations and assessments in the ROBoto2
  dataset are licensed under the [Creative Commons Attribution-NonCommercial 
  4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

Third-party materials, including source clinical trial articles,
excerpts from those articles, and materials from the Cochrane RoB 2
instrument, are excluded from these licenses and remain subject
to their respective copyright and licensing terms.

## Citation

If you use ROBoto2 or its dataset in your research, please cite
[Hevia et al. (EMNLP 2025)](https://aclanthology.org/2025.emnlp-demos.2/)

```bibtex
@inproceedings{hevia-etal-2025-roboto2,
    title = "{ROBOTO}2: An Interactive System and Dataset for
             {LLM}-assisted Clinical Trial Risk of Bias Assessment",
    author = "Hevia, Anthony and
              Chintalapati, Sanjana and
              Lai, Veronica Ka Wai and
              Tam, Nguyen Thanh and
              Wong, Wai-Tat and
              Klassen, Terry P and
              Wang, Lucy Lu",
    booktitle = "Proceedings of the 2025 Conference on Empirical
                 Methods in Natural Language Processing:
                 System Demonstrations",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-demos.2/",
    doi = "10.18653/v1/2025.emnlp-demos.2",
    pages = "12--25"
}
```
