# Ustainability Capstone - Decarbonizing Travel 
Analysed and cleaned training, testing dataset using different data preprocessing techniques and tools, trained the Random Forest  classifier model using training dataset and predicted whether the trip is High Carbon trip or not, using testing dataset.
# Project Workflow: Part 1 - Step-by-Step  
# Phase 1: Environment Setup & Data Prep 
# Phase 2: Data Modeling 
1. Data Pool Integration: Upload the CSV files into a Celonis Data Pool. 
2. Create Relationships: Link the tables to allow for granular filtering. The TripID is the 
common key across the travel data, event log, and attributes. 
○      Minimum Requirement: Ensure the CarbonEmission_kgCO2e field is 
correctly mapped. 
# Phase 3: Process Analysis & Dashboarding 
❖ Process Discovery: Build a Process Explorer and Variant Explorer using the  
public_trip_event_log.csv. Identify bottlenecks or "out-of-policy" behaviors. 
❖ Build Views: Create at least three distinct dashboard tabs focusing on: 
○      Emissions Overview: High-level KPIs (Total CO2, Costs). 
○      Benchmarking: Emissions by Region or Business Unit. 
○      Emission Drilldown: With actionable Insights: Identifying specific metrics 
(e.g., Flight vs. Train).
# File Manifest & Descriptions 
# Core Datasets (CSV) 
●      public_trip_data.csv: The master data table. Contains trip details (locations, 
transport type, costs) and pre-calculated carbon emissions. Use this for the 
standard project path. 
●      public_trip_event_log.csv: The activity table. Contains timestamps for every step 
of a trip (Booking -> Approval -> Departure -> Reimbursement). Essential for the 
Process Explorer. 
●      public_trip_event_attributes.csv: Contextual data. Provides specific reasons for 
policy exceptions, flight cancellations, or hotel changes. Use this to enrich your 
analysis of why certain process variants occur. 
# Documentation  
●      Sustainability Capstone Outline: Decarbonizing Travel Provides the business case, 
the "Net Zero by 2030" goal, and the evaluation criteria for your final presentation. 
●     <FullName>_Project Use this template to submit your presentation. 
# Part 2 -  High-Carbon Trip Prediction Challenge
The objective of this challenge is to develop a binary classification model that predicts
whether a business trip belongs to the HighCarbon class based on the information avail
able before the trip is undertaken.
Participants are encouraged to perform comprehensive exploratory data analysis, en
gineer informative features, and develop robust machine learning models that generalise
well to unseen data
