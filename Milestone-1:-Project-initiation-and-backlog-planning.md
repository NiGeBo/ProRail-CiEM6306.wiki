<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ProRail Project Advanced Data Science</h1><h2>Milestone 1: Project initiation and backlog planning</h2><p><strong>Authors:</strong><br>J.Q. Steenstra (5064740)<br>R.S. Kleijwegt (6305733)<br>G. Leite Savegnago (5454379)<br>N.J.F. Genevée--Boucheret (6808034)</p><p><strong>Date:</strong> September 2026</p><hr><h1>1. Introduction</h1><p>This document presents the project initiation and corresponding backlog for the ProRail train path analysis project. Each year, ProRail receives requests concerning changes to planned train paths. These requests can arise for different reasons and may vary in scope and characteristics. At the same time, similarities are expected to exist between requests submitted in different timetable years.</p><p>ProRail has therefore initiated this project to use data analysis to identify which types of train path changes recur annually and to determine the nature of these recurring changes. By gaining insight into these patterns, ProRail aims to better anticipate future changes in the annual timetable planning process. This can support more efficient planning and help manage expectations regarding future train path requests.</p><h1>2. Research Questions</h1><p><strong>Main research question:</strong></p><p>What recurring requests can be identified in ProRail’s annual train path planning process and how can these changes be characterized and categorized?</p><ol><li><p>What kind of changes are done?</p></li><li><p>Which changes recur in both years samples?</p></li><li><p>How can these recurring changes be characterized and categorized?</p></li></ol><h1>3. Data Sources</h1><p>The needed data to answer the research questions and their availability are described below.</p>
Data | Explanation | Availability
-- | -- | --
Identification of a request | Link records to the same request | Available
Requested origin and destination | Define the requested train path | Available
Identification of a train/service | Match similar services across years | Available
Identification of the timetable year | Identify recurrence across years | Available
Request type and planning context | Classify the type of request | Available
Requested operating days | Identify requested service days | Available
Requested route | Define the requested route | Available
Final planned route | Detect route changes | Available
Requested departure and arrival times | Define requested timing | Available
Final departure and arrival times | Measure timing changes | Available
Requested train characteristics | Describe requested train properties | Available
Final train characteristics | Detect operational changes | Depends on the characteristics
Request outcome and status | Determine the final outcome | Available
Reason for the change | Explain why changes occurred | It is not quantitative and there are a lot of abbreviations

<p><em>Table 1. Required data for analysing recurring train path requests and changes.</em></p><p>A number of the columns in the data use abbreviations whose meaning we do not have.</p><p>Only two years of data are available. To identify real correlations, more data is needed.</p><hr><h1>4. Methods</h1><p>The project will be based on data cleaning, data analysis, and feature engineering to find characteristics that can be used to classify recurring requests.</p></body></html><!--EndFragment-->
</body>
</html>