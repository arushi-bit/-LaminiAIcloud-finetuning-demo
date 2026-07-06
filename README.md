# Fine-Tuning with Lamini AI Cloud

A small example project demonstrating how to fine-tune (tune) a large language model using the [Lamini](https://www.lamini.ai/) cloud platform.

## What it does

`finetune.py` builds a small Q&A dataset about the Lamini platform itself, then submits a fine-tuning job to Lamini's cloud API against the `meta-llama/Meta-Llama-3-8B-Instruct` base model.

## Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

## Setup

This project uses a Lamini API key. Set it as an environment variable instead of hardcoding it in source:

```bash
# .env
LAMINI_API_KEY=your_api_key_here
```

Load it in code with `python-dotenv` and `os.environ`, e.g.:

```python
import os
from dotenv import load_dotenv
import lamini

load_dotenv()
lamini.api_key = os.environ["LAMINI_API_KEY"]
```

## Usage

```bash
python finetune.py
```

This will submit a tuning job to Lamini using the sample dataset defined in `get_data()`. You can edit the `data` list and `finetune_args` (e.g. `learning_rate`) to customize the training run.
