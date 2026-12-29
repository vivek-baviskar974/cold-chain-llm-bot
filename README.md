# Cold-Chain Logistics Assistant

I built a chat bot that answers cold-chain food transport questions from six public documents. Drivers, dispatchers and warehouse staff often need one exact rule quickly, like the transit temperature of okra or what to do when a reefer stops. General chatbots often answer with no source, so this one shows the document and page under each answer.

The notebook uses Qwen2.5-1.5B-Instruct with LoRA fine-tuning, document search and a Gradio chat window. It also reads fruit and vegetable limits and load groups straight from the USDA handbook tables, gives fixed hold/check/record/decide steps for temperature failures, and refuses off-topic or unsafe questions.

## Files in this repo

- `Cold_Chain_Logistics_Assistant.ipynb` - full notebook (data audit, charts, tests, training, LIME, Gradio demo and checks)
- `data/` - the 6 public PDFs plus `test_questions_40.csv` and `messy_questions_10.csv`

## Documents used

- USDA / UF IFAS perishable foods transport handbook (`perishable_foods_handbook.pdf`)
- FSSAI Schedule 4 (`fssai_schedule4.pdf`)
- US FDA 21 CFR Part 1, Subpart O (`us_rule_21cfr1_subpart_o.pdf`)
- Codex food hygiene, CXC 1-1969 (`codex_food_hygiene_cxc1.pdf`)
- Codex milk code, CXC 57-2004 (`codex_milk_cxc57.pdf`)
- Codex bulk transport, CXC 47-2001 (`codex_bulk_cxc47.pdf`)

## Results

The six PDFs gave 644 chunks. Cleaning and a topic filter left 593, and dropping very short ones left 552. I split them by page into 440 train, 62 validation and 50 test chunks, which gave 793, 55 and 47 QA pairs after filtering.

- Base model (penalty 1.0): ROUGE-L 0.248, similarity 0.769
- LoRA fine-tuned (lr 0.0002, stopped at epoch 3 of 8, best epoch 1 with val loss 0.909): ROUGE-L 0.367, similarity 0.820
- Fine-tuned with retrieval (k=3): ROUGE-L 0.522, similarity 0.873

On validation questions, meaning search found the right page in the top 3 for 76.4%, and both meaning with words and reranking got 81.8%. Because of the tie, the code used meaning with words. On test questions it hit 89.4%.

On the separate 50-question run (40 normal, 10 messy, all drafted with AI help), the full bot answered 43 from the model, 6 from the handbook tables and 1 from the failure rule. No warnings fired (0 warnings), so this run does not test whether the warning catches a wrong number. Average time was 1.66s against 1.90s for search with the model.

## How to run

Open `Cold_Chain_Logistics_Assistant.ipynb` in Google Colab or Kaggle with a T4 GPU (turn Internet on in Kaggle) and run all cells from the top. The PDFs and question CSVs download from this repo automatically. Set `fast_check = True` in the setup cell if you only want to check that every cell runs.

A full run takes about 1 to 1.5 hours on a T4 GPU. The Gradio chat opens near the end with a temporary public link.

## Limits

This bot helps staff find the right page quickly, not replace a qualified person. The test set is small, the QA pairs were written by the base model and the 50 extra questions were drafted with AI help rather than an expert, and the fixed rules look for set words so they can miss differently worded questions. It also made mistakes in the 50-question run (such as losing "head lettuce" when splitting a two-part question, reversing the US transshipment rule on Q26, and partial answers on Q31 and Q35), and the 50 answers are saved unmarked in Drive. I changed the cleaning and search code after an earlier run of these questions, so this is not an unseen test.
