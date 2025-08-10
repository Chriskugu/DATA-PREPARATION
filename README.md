# DATA-PREPARATION

This project merged healthcare records, GDP data, and COVID-19 statistics to analyze potential correlations between economic factors, patient demographics, and pandemic outcomes. Key insights:

Medication trends (e.g., Lisinopril more common in males).

GDP-COVID relationship (higher GDP countries had more reported cases but lower death rates).

Data quality challenges (inconsistent date formats, name mismatches).

# Ethical Considerations

## Data Modifications

Standardized formats (dates, gender, medication names).

Synthetic country assignments (since real patient-country links were missing).

GDP averaging (1980s data used as a proxy for economic health).

## Legal & Regulatory Compliance

HIPAA/GDPR: Patient names were kept but could be pseudonymized.

Public data: COVID and GDP datasets are open-source.


## Risks & Assumptions

Risk: False correlations (e.g., assuming last names correspond to countries).

Assumption: GDP from the 1980s impacts modern COVID outcomes.


## Data Sourcing & Verification

Healthcare data: Synthetic but realistic.

GDP data: Sourced from Wikipedia .

COVID data: From a public API .


## Mitigation Strategies

Anonymization: Replace real names with IDs in production.

Transparency: Clearly state data limitations.

Bias checks: Verify if GDP data skews toward wealthier nations.


# Conclusion

- The healthcare dataset transformation involved standardizing patient demographics, medical information, and visit history. Changes included normalizing date formats, standardizing medication names, and validating data quality. Healthcare data falls under strict regulations like HIPAA (US) or GDPR (EU), requiring careful handling of PHI. Assumptions were made about medication name variations and valid date ranges. While this appears to be synthetic data, real healthcare data should be obtained through proper channels with patient consent
- For wikipedia The transformations modified the original Wikipedia data (public but unverified)by: Removing citations/footnotes, which could obscure data provenance. for Legal/Regulatory Guidelines: Wikipedia data is CC-BY-SA licensed, requiring attribution. GDP figures from the IMF may have usage restrictions. Misrepresenting GDP projections could violate ethical guidelines if used for policy decisions. Standardizing country names, potentially introducing geopolitical biases.Converting GDP values to numeric .
- COVID data: From a public API reputable but may have reporting biases This project highlights how merging disparate datasets can reveal insights but also introduces ethical challenges. Proper anonymization, source verification, and transparency are critical when handling sensitive data.
