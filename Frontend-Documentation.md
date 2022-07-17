# About

This page contains documentation for the files in the `/frontend/playground-frontend` directory of the Github repo. This page is regularly updated when new changes are added to these files.

The platform used to build the frontend is ReactJS without Bootstrap (emphasis added as adding Bootstrap will force us to change many style elements). 
For architecture design, the user may read [Architecture.md](https://github.com/karkir0003/Deep-Learning-Playground/blob/main/.github/Architecture.md) located in the repo.

# General Navigation
![image](https://user-images.githubusercontent.com/40067313/179382045-9102d140-61a5-492e-bc6a-ba9ea4e25ed8.png)
The current UI has four main navbar items:
- `Home` is the main and root page of this web application
- `About` provides information on the motivation and technical stack used in this program
- `Wiki` provides further information on the layers used and a demo video for new users
- `Feedback` allows a user to send feedback to the DLP team via web form

# Home
Where the magic happens. This page is rendered by `Home.js` which utilizes most of the components and hosts the primary function of the app. 

## High-level functionality
Given a set of possible layers and parameters in `settings.json`, the file generates the given UI that allows the user to drag and drop the intended layers, specify the arguments of the layers, and choose the additional parameters such as `Epochs` number. These parameters and layer information are then passed to the backend's Flask route at `/run`, waits for the backend to return a JSON message, successful or not, and then renders the results based on that JSON message. 

In the good case scenario, all appropriate visualizations are rendered depending on the problem type. Some, like the confusion matrix, AUC/ROC plot, and Loss results are hidden in a Regression problem. On the other side, if the train session fails for whatever reason, e.g., inputting invalid Linear layer `in` and `out` arguments, a truncated stack of the error message raised by the backend will be caught and given to the frontend where that error message will be displayed in lieu of the results. The user may opt to receive an email copy of the results before they train their data