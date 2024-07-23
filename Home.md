# Welcome to the ACUNAO wiki!

## Description
An AI assistant as a domain expert of the lab’s documents that has the ability to answer users’ queries accurately. The user must be able to trust the answers given by the AI assistant and give input in order for the AI assistant to continuously learn how to better respond to users’ queries. 

Due to the rapid growth of AI, especially since the launch of ChatGPT, there has been a drastic increase in AI products and services. These products and services have mostly been developed to appeal to the general public. There is a lack of AI solution to support interdisciplinary research labs whose documents could accumulate so quickly, which leads to misplaced or forgotten information. The nature of these documents also poses as a problem since they are generally complex and confidential. ACUNAO aims to bridge this gap.

## Wiki Purpose
The purpose is this wiki is to set guidelines for GitHub practices and document issues, solutions, and ideas. Examples of good wikis can be found here: https://github.com/MyHoneyBadger/awesome-github-wiki?tab=readme-ov-file

## Testing Document
As of July 23, 2024, testing has been done using the `ips-revised-handbook-2022-2023.pdf` on questions found in this Excel sheet: [link to Excel sheet](https://miamiedu.sharepoint.com/:x:/r/sites/U-LINKAI/Shared%20Documents/General/progress/2024-07-03_report_prototype_one/supporting_files/[questionstest.xlsx](https://miamiedu.sharepoint.com/:x:/r/sites/U-LINKAI/Shared%20Documents/General/progress/2024-07-03_report_prototype_one/supporting_files/questionstest.xlsx?d=w56d9ad4f5c32481c9e45d01bd787f6d1&csf=1&web=1&e=KCNJT4)?d=w56d9ad4f5c32481c9e45d01bd787f6d1&csf=1&web=1&e=KCNJT4)

## Installation
To set up ACUNAO AI locally, follow these steps:

1. **Clone the repository**
```
git clone https://github.com/luquelab/ACUNAO.git
```
2. **Navigate to project directory**
```
cd ACUNAO
```
3. **Create a virtual environment**
```
python3 -m venv venv
```
4. **Activate the virtual environment**

For macOS and Linux: ```source venv/bin/activate```

For Windows: ```venv\Scripts\activate``` or ```.\venv\Scripts\Activate.ps1```

5. **Install dependencies**
```
pip install -r src/requirements.txt
```
6. **Run the application**
```
streamlit run src/app.py
```

## Project History
This is an evolving repository
Started: 2024-06-03

End: Ongoing

## Maintainers
[@LuqueLab](https://github.com/luquelab)

### Contributors
This project exists thanks to all the people who contribute.  
[@LuqueLab](https://github.com/luquelab)

## License
This project is licensed under a license.

------
The syntax of markdown files (.md) is CommonMark unless specified otherwise (https://commonmark.org/help/)
