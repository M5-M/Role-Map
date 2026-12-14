# Role-Map

Role Map: Human-AI Responsibility Mapping Tool

Project Overview

Role Map is a prototype designed to help organizations identify which workplace tasks are best suited for AI, human employees, or shared responsibility. The goal is to support better decisions about how tasks can be divided between people and AI while keeping human oversight involved.

This prototype uses a rule-based recommendation system and fictional customer service job information. It is intended for demonstration and educational purposes and has not been scientifically validated.

Features

Enter job information and identify workplace tasks.

Add, edit, and remove tasks.

Rate tasks using five factors: repetitiveness, human judgment, human interaction, risk and accountability, and human oversight.

Generate AI, Human Employee, or Shared Responsibility recommendations.

Override recommendations and provide explanations.

Review task recommendations and summary results.

Download task results as a CSV file.

Technology Used

Python

Streamlit

Pandas

How to Run the Application

Install Python.

Clone or download this GitHub repository.

Open a terminal in the project folder.

Install the required packages:

pip install -r requirements.txt

Start the application:

streamlit run app.py

Data and Privacy

Role Map uses fictional sample data for demonstration. The prototype does not connect to external AI services or an external database. Users should not enter confidential employee, customer, or organizational information.

Task information is handled within the Streamlit session. Users may download results as a CSV file.

Limitations

Role Map uses predefined rules rather than a trained machine learning model. Its ratings and recommendation thresholds have not been scientifically validated. Recommendations should not be treated as final decisions about employee responsibilities. Human review and judgment are necessary.

Future Improvements

Future versions could include additional job categories, more extensive usability testing, validated task assessment criteria, improved accessibility, and additional human oversight features.

Live Prototype

https://role-map-cpczbvylrdqgxayy5kztuh.streamlit.app/
