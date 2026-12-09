# hcde-410-final
TikTok Video Length and Audience Engagement
Author: Shay Okita
Course: HCDE 410

Project Overview
This project examines the relationship between TikTok video length and audience engagement. I compared engagement rates across short, medium and long videos to determine whether shorter videos tend to have higher engagament rates. I also examined likes, comments and shares individually.

Data Source
I am going to use DataHive AI's TikTok Videos dataset which is a public sample of 2060 videos. It includes duration, views, likes, comments, shares and creator and posting details. I'll compare engagement rates by looking at likes, comments and shares relative to views across different video lengths. The dataset is licensed under CC BY-NC 4.0 for attributed, noncommercial use. Link: https://huggingface.co/datasets/datahiveai/Tiktok-Videos
Cleaned dataset: 2,048 videos
The dataset is loaded diretcly from Hugging Face when the notebook is run.

Main findings: 
- Shorter videos had the highest median engagement rate at 10.007%
- Medium videos had a median engagement rate of 6.757%
- Long videos had the lowest median engagement rate of 5.404%
- Longer videos had higher median comments and share rates
- The dataset only represents four creators, which limits how much the findings can be generalized to all TikTok videos.


How to Run
1. Open Final Project Report.ipynb in JupyterHub or Jupyter Notebook.
2. Make sure the kernel is set to Python 3.
3. Make sure pandas, NumPy and Matplotlib are installed.
4. Select Restart Kernel and Run All Cells.

An internet connection and access to the Hugging Face dataset are required. The notebook automatically loads and cleans the dataset, calculates engagement rates and generates the graphs used in the report.

License: 
The original code in this repository is licensed under the MIT License. The TikTok dataset remains subject to its original CC BY-NC 4.0 license.

AI Use Disclosure
I used ChatGPT to help write and troubleshoot my Python code, as well as feedback on the organization and wording of my report. The final research decisions, analysis and conclusions reflect my own understanding of the project and its findings.