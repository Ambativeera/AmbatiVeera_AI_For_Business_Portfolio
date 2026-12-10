Applied AI Solutions for Business and Technology<br>
Veera Raghava Reddy Ambati<br>

Reflection

Across the seven modules, I learned to define what a useful prediction would look like before choosing a model. In the housing project, that meant asking how far an estimate was from the actual value. In the handwritten digit project, I needed to distinguish a missed 3 from another digit incorrectly labeled as a 3. The decision tree assignment showed me why it is worth testing more than one approach. Trees trained on smaller samples made different mistakes, and their combined vote was more accurate than the single tuned tree. By the time I reached text classification, I also understood that an error can begin before training. Cleaning “Call me now!” down to “now” removed the action that gave the message its meaning.<br>

I developed a practical way to prepare data, tune models, and check results. For numerical data, I learned when to scale measurements and how to decide how many principal components to keep by checking the share of variation they capture. For text, I compared messages before and after cleaning to see exactly what the classifier would receive. I used cross-validation to compare support vector machine settings and tree depths, and I learned to use validation loss to decide when to stop training a neural network. Visualization helped me check my conclusions. A plot of predicted and actual labels could look convincing even when it showed only part of the test set. I learned to check that visual impression against the full results, using error in dollars for housing estimates and a confusion matrix for classification.<br>

These projects prepared me to evaluate whether a model would be useful in a business setting. If I were building a system to route IT support tickets, I would first review ambiguous cases with the support teams and agree on the correct destination for each one. I would compare a simple baseline with a tuned model on a later batch of tickets, then examine which types of requests it sends to the wrong team. Sending a routine request to the wrong queue creates rework, while misrouting an urgent outage can delay a response. I would present those errors separately so the team could decide which tickets to route automatically and which still need human review.

AI Statement<br>

I used Gemini in Google Colab to help write code and explanations for the Wine project, including the plot comparing predictions with actual classes. I checked what the plot showed against the score for the full test set. In the SMS project, I used AI to review the training code, spot a duplicated training step, and revise how the test set was kept separate. I also used AI to help draft this portfolio reflection from my earlier project work.<br>

Projects completed in this course:<br>

- Project 1 Chapter 1: Machine Learning Review<br>
- Project 2 Chapter 3: Classification<br>
- Project 3 Chapter 5: Support Vector Machines<br>
- Project 4 Chapter 6: Decision Trees<br>
- Project 5 Chapter 8: Dimensionality Reduction<br>
- Project 6 Chapter 10: Artificial Neural Networks<br>
- Project 7 Chapter 16: Natural Language Processing<br>

Link to the Project Notebooks:<br>
https://colab.research.google.com/drive/1EGTuibH3i5CxV1g7s-tfWvHi05KSlLsK?usp=sharing<br>
