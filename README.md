# hcde-410-final
TikTok Video Length and Audience Engagement
Author: Shay Okita
Course: HCDE 410

Project Overview
This project examines the relationship between TikTok video length and audience engagement. I compared engagement rates across short, medium and long videos to determine whether shorter videos tend to have higher engagament rates. I also examined likes, comments and shares individually.

Videos were divided into three length categories:
Short: Under 15 seconds
Medium: 15–60 seconds
Long: Over 60 seconds

Research Questions:
How does video duration relate to audience engagement rate among a sample of TikTok videos, comparing three length categories: under 15 seconds, 15–60 seconds, and over 60 seconds?

How does TikTok video length relate to different types of audience engagement, and are shorter videos consistently associated with higher like, comment and share rates?

Data Source
The dataset used in this project is DataHive AI's TikTok Videos dataset, available through Hugging Face.

Dataset: https://huggingface.co/datasets/datahiveai/Tiktok-Videos

The dataset is licensed under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

Dataset license: https://creativecommons.org/licenses/by-nc/4.0/

The original dataset is not included in this repository to avoid unnecessary redistribution and respect the original data source and its licensing terms. The notebook loads the dataset directly from Hugging Face, and the .gitignore file prevents local CSV files from being accidentally uploaded.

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
I used ChatGPT to help write and troubleshoot my Python code, as well as feedback on the organization and wording of my report and creating my README file. The final research decisions, analysis and conclusions reflect my own understanding of the project and its findings.