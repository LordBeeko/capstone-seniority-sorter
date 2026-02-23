Capstone Written Responses (Draft)

🟢 Question 1 — Problem Definition



Draft:



The objective of this project was to explore whether job seniority can be predicted based on the technical skills listed in job postings. In the data science and analytics job market, roles are often differentiated by skill expectations, but these distinctions are not always obvious to job seekers or career advisors. Understanding which skills are associated with senior roles can help individuals prioritize learning pathways and better interpret job requirements.



The dataset consisted of over 12,000 data science–related job postings, including information on job level and required skills. By analyzing patterns in skill presence, the project aimed to determine whether there is a measurable relationship between specific technical competencies and the likelihood that a role is classified as senior.



This problem is worth solving because it provides actionable insight into how skill demand aligns with career progression. Job seekers can use this information to identify which skills are most valuable for advancing their careers, while workforce analysts and educators can better understand market expectations.



A useful outcome for this project was the development of a predictive model capable of estimating whether a role is senior based on its listed skills, along with insights into which skills contribute most strongly to that prediction.



🟢 Question 2 — Approach \& Tool Selection



Draft:



The project followed a structured data analysis workflow beginning with exploratory data analysis to understand the dataset’s structure and identify potential variables of interest. The dataset was selected because it is a real-world, publicly available collection of job postings, making it suitable for demonstrating practical data processing and machine learning techniques.



The approach involved merging job posting data with skill information and creating a binary target variable representing senior versus non-senior roles. Text-based skill lists were transformed into numerical indicator features (e.g., presence of Python or Spark) to make them usable for modeling.



Logistic Regression was chosen as the primary machine learning technique because the problem is a binary classification task and the model offers interpretability, allowing examination of how each skill influences predictions. Python and the pandas library were used for data manipulation and cleaning due to their flexibility and industry relevance, while scikit-learn was used for modeling because it provides reliable and well-documented machine learning tools.



Alternative approaches considered included more complex models such as decision trees or ensemble methods, but these were not selected because the goal of the project was to demonstrate clear reasoning and interpretability rather than maximizing predictive performance.



🟢 Question 3 — Reflection



Draft:



One of the most significant lessons from this project was the importance of exploratory data analysis before committing to a specific research question. An initial idea focused on analyzing entry-level experience requirements, but examination of the dataset revealed that entry-level labels were not sufficiently represented. This prompted a pivot to predicting seniority based on skills, which aligned more closely with the available data and ultimately resulted in a clearer and more feasible project.



The feature engineering stage highlighted how transforming raw text into structured variables is often the most critical step in a machine learning workflow. Converting skill descriptions into indicator features made it possible to quantify relationships that would otherwise remain hidden in unstructured text.



While the model achieved strong predictive accuracy, one limitation is that the analysis only considered a small set of selected skills and did not account for other potentially important factors such as years of experience or job responsibilities described in text. In a future iteration, incorporating more advanced text processing techniques or additional features could improve predictive depth and insight.



Overall, the project strengthened my understanding of how to move from an initial idea to a complete analytical workflow, including defining a problem, preparing data, selecting appropriate tools, and interpreting results. It reinforced the importance of aligning analytical methods with the available data and maintaining flexibility when initial assumptions do not hold.

