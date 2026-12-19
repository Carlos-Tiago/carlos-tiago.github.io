# A view into my portfolio! Welcome :).

## Liverpool homes 

**The idea:** Which price should a house with certain characteristics and location have? Is this over under/overvalued? This property does not list the number of bedrooms... what is it likely to be?............. What if we could know?
Data source: Zoopla (after checking their robots.txt at the time)

[**Architecture diagram**](images/homes_liverpool/diagram_technologies_used_software_integration.png)

**Tech Stack:**
  - JupyterLab (IDE)
  - Python
    - BeautifulSoup (web scraping)
    - pandas (data manipulation)
    - psycopg2 (PostgreSQL library)
    - scikit-learn (machine learning models)
    - matplotlib (data visualization library)
  - PgAdmin4 (database),
  - Power BI (dashboards))
  - Git(Hub) (repository)
  - LaTeX (report)

**Outcomes:** 
  - Automated data collection and database ready to receive new data as it is fetched
  - [2 regression algorithms](images/homes_liverpool/regression_results.PNG) and [2 classification algorithms](images/homes_liverpool/classification_results.PNG) able to reach around 90% accuracy
  - 2 Power BI dashboards -
    - [One](images/home_liverpool/dashboardoriginal_data.PNG) displaying information with cleaned data, such as average unit price for street, # of listings per agent, slicer which can filter results for a given keyword (ex: houses with "garden2 in the description only), and much more;
    - [Another](images/home_liverpool/dashboardoriginal_data.PNG) displaying metric results of machine learning algorithms depending on the preprocessing procedures used (ex: different scalers) 

**Code:** [link](https://github.com/Carlos-Tiago/MyDSProj_homes_liverpool/tree/main/code)

**Report:** [link](https://github.com/Carlos-Tiago/MyDSProj_homes_liverpool/tree/main/report)

---

## Finance

**The idea:** Having a project where financial data (in this case ETFs) is used. Additionally, this project showcases data acquired via (JSON) API requests, local storing for persistence, dataframe integration (ex: countries are merged to represent a region), data cleaning and feature transformation, and lastly univariate and multivariate time-series analysis.

**Tech Stack:**
  - JupyterLab (IDE)
  - Python
    - json (API requests)
    - pandas (data manipulation)
    - matplotlib (data visualization)  
  - Git(Hub) (repository)

**Outcomes:**
  - Automated data collection from a JSON API related to ETF data. Care to include data from the same investment firm for a fairer analysis between ETFs)
  - Cleaned and integrated data alongside feature creations (ex: decoupling dates for easier manipulation)
  - Displayed with code a [univariate time-series](images/finance/univariate_time_series_analysis.PNG) (easily customizable to show different ETFs)
  - Extended the analysis to a [multivariate time-series on EU ETFs representing countries](images/finance/multiivariate_time_series_analysis_eu.PNG) as well as a [worldwide one by region](images/finance/multiivariate_time_series_analysis_world_regions.PNG). The time-frames "month/year" and "month" only were available to see both a continuous progression and a month-dependent behaviour
  - Explored not just what was shown in the plots, but also the reasons connected with what was being seen (ex: price fall period coinciding with Ukraine being invaded) 

**Code:** [link](https://github.com/Carlos-Tiago/MyDS_Finance_project/tree/main/code)

---

## Atmospheric Microwave Propagation

**The idea:** Develop a project in an area of personal interest (Solar energy) related to electromagnetic waves and <ins>geospatial</ins> data, in order to support an application.

**Data:** real-world meteorological observations taken at the Onsala Space Observatory and physically simulated propagation measurements derived from that data

**Tech Stack:**
  - JupyterLab (IDE)
  - Python
    - xarray (library to open a data file in NetCDF format)
    - pandas (data manipulation)
    - scikit-learn (machine learning model + perf. metric)
    - matplotlib (data visualization)  
  - Git(Hub) (repository)

  **Outcomes:**
  
  Correlation analysis 
  - Examined the [relationship between the abundance of water vapour and the Zenith Wet Delay](images/atmospheric_microwave_propagation/correlation_WVP_ZWD.png).
    - Value: The direct proportionality cements the premise that water vapour in the atmosphere is tied to signal delays
  - Assessed [how the transmission rate of the wave signals varies according to the frequency of the telescopes' receiver](images/atmospheric_microwave_propagation/correlation_transmissionrate_frequency.png).
    - Value: enabling the choice of the frequency which will more likely ensure a stronger wave signal capture.
    - Extra: Also noticed an absorption dip  at 22 GHz, coinciding with the water vapour radiation absorption line (and thus hinting at it absorbing solar radiation).
  - Used airmass data to investigate [how a telescope's elevation angle impacts the reception of the electromagnetic waves](images/atmospheric_microwave_propagation/correlation_TR_SEA.png).
    - Value: the results exposed the more forgiving measurement angle range

  Threshold analysis (´data manipulation)  
  - Computed wave signal attenuations from the values of a feature and checked [which thresholds would meet the 50, 90, 95 and 99 percentiles](images/atmospheric_microwave_propagation/correlation_attenuationaccounted4_AP.png).
    - Value: This information allows a receiver's design to know, for a given frequency, how much sensitivity to include based on attenuation values, in order to ensure X% (e.g., 95%) of the measurements would be successfully received
   
  Correlation analysis (2) 
  - Used a heatmap to get an indication on [how ground pressure, temperature and relative humidity correlate to wave signal transmission rates](images/atmospheric_microwave_propagation/correlation_P_T_RH__TR.png)
    - Value: This could allow for an initial educated guess on whether the target variable has any strong predictors.

  Regression Analysis (machine learning)
  - Implemented a Random Forest model to study whether ground pressure, temperature and relative humidity could be used together to forecast wave signal transmission rates. [An accuracy (1 - MAPE) of ~96%](images/atmospheric_microwave_propagation/regression_result_rf.PNG) points towards a strong possibility.
    - Value: This result encourages the measurement of these variables to maximise signal strength while also avoiding costly retries. It also shows that despite the heatmap showin there is no particularly strong predictor, that does not necessarily imply the target variable can't be predicted with high certainty.


  **Code:** [link](https://github.com/Carlos-Tiago/MyDS_AtmosphericMicrowavePropagation_project/tree/main/code)
