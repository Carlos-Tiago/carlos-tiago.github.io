# carlos-tiago.github.io


The idea: Which price should a house with certain characteristics and location have? Is this over under/overvalued? This property does not list the number of bedrooms... what is it likely to be?............. What if we could know?
Data source: Zoopla (after checking their robots.txt at the time)

[Architecture diagram:](images/homes_liverpool/diagram_technologies_used_software_integration.png)

Tech Stack:
  - JupyterLab (IDE)
  - Python
    - BeautifulSoup (web scraping),
    - psycopg2 (PostgreSQL library)
    - Scikit-learning (machine learning models)
  - PgAdmin4 (database),
  - Power BI (dashboards))
  - Git(Hub) (repository)
  - LaTeX (report)

Outcome: 
  - Automated data collection and database ready to receive new data as it is fetched
  - 2 regression algorithms and 2 classification algorithms able to reach around90% accuracy
  - 2 Power BI dashboards -
    - One displaying information with cleaned data, such as average unit price for street, # of listings per agent, slicer which can filter results for a given keyword (ex: houses with "garden2 in the description only), and much more;
    -  Another displaying metric results of machine learning algorithms depending on the preprocessing procedures used (ex: different scalers) 



A consistent card per project. Include the problem, data source, architecture diagram, stack, outcome and links to the code.
