IPL Predictor AI – Match Winner Prediction


Live application: https://ipl-predictionn.vercel.app/


Project overview
IPL Predictor AI is an educational machine-learning web application that demonstrates how match-related factors can be used to estimate which of two IPL teams is more likely to win.

The live application describes itself as a Logistic Regression model trained live in the browser. Its walkthrough states that it uses 900 synthetic matches, with 720 records for training and 180 records held back for testing.

The prediction interface asks the user to select Team A, Team B, venue, toss winner and toss decision, and enter each team's number of wins in the last five matches.
Dataset included
ipl_match_prediction_synthetic_dataset.csv contains 900 generated example matches. It is a presentation/training-style dataset designed around the inputs described by the live application.
Dataset columns
Column	Meaning
match_id	Synthetic match record ID
team_a	First selected team
team_b	Second selected team
venue	Match venue
team_a_strength	Illustrative rating for Team A
team_b_strength	Illustrative rating for Team B
team_a_form_last5	Team A wins in its last five matches (0–5)
team_b_form_last5	Team B wins in its last five matches (0–5)
home_team	Team associated with the venue, or Neutral
toss_winner	Team that won the toss
toss_decision	Bat or Field
chase	1 if toss winner chose to field; otherwise 0
team_a_won	Target label: 1 = Team A won, 0 = Team B won


Important: The CSV is newly generated synthetic demonstration data. It is not an official IPL scorecard dataset, not scraped from real match results, and not guaranteed to be the exact 900-row dataset embedded in the deployed website. The public page confirms that the website's own 900 matches are synthetic, but the underlying private rows and exact team-strength values are not exposed in the page text. The ratings and outcomes in this downloadable CSV are illustrative.
Machine-learning algorithm
Logistic Regression is a supervised classification algorithm used to estimate the probability of a binary outcome. Here, the two outcomes are Team A winning or Team B winning.

The live page presents the model in sigmoid form:

P(A wins) = 1 / (1 + exp(-(w0 + w1*strength + w2*form + w3*home + w4*toss + w5*chase)))

The coefficients (w0 to w5) are learned during training in the application's model workflow.
Project workflow
1. Prepare match records with team, venue, form and toss information.
2. Convert categorical fields into numerical model inputs.
3. Split 900 examples into 720 training records and 180 test records, as described by the live application.
4. Train a Logistic Regression classifier using the training records.
5. Evaluate predictions against the held-out test records.
6. Enter a hypothetical match in the web interface and display the estimated probability for Team A.
Features
- Select two IPL teams.
- Select the match venue.
- Select toss winner and toss decision.
- Enter each team's recent form (wins in the last five matches).
- View the predicted winning probability.
- Educational walkthrough of model training and testing.
Technologies
- HTML, CSS and JavaScript for the browser interface (as represented by the live page).
- Logistic Regression for binary classification.
- Vercel for deployment and hosting.
Confirm exact libraries and implementation details from the source repository before listing additional technologies in a formal report.
Running the project
Open the live application at the URL above. For local execution, download or clone the source repository and follow its project-specific instructions. The repository URL was not supplied with this request, so this README does not assume a particular folder structure or build command.
Limitations
- The match data and team-strength ratings are synthetic and illustrative.
- The model is not validated against official IPL historical results.
- Team form, toss and venue alone cannot capture all match conditions, such as playing XI, injuries, weather, pitch conditions and in-game events.
- Predictions are not reliable real-world forecasts.
Disclaimer
This project is an academic demonstration only. It is not intended for betting, gambling, financial decisions, or authoritative IPL forecasting. All match records in the included CSV are synthetic.
