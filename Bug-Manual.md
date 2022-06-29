# Bug Manual
Place to put common bugs + how to fix them (as a developer). PLEASE KEEP THIS PAGE UPDATED

## Tips:
* Never modify files while running them
* Git CMD, Anaconda Prompt, CMD Prompt (Windows), GitKraken are helpful


## Troubleshooting:

1. **Issue:** Can’t delete /node_modules directory (Windows)
 
**Fix:** Make sure that the `Deep-Learning-Playground` folder is outside of OneDrive. OneDrive has tendency to sync and that takes a while since `/node_modules` directory is HUGE!


2. **Issue:** Dev Server has been initialized using an options object that does not match the API Schema. -options.allowedHosts[0] should be a non-empty string
 
**Fix:** Go into `package.json` in `frontend/playground-frontend` directory in the project, change `react-scripts` version from `5.*` to `4.0.3`. Then, run `npm install` followed by `npm start` and ensure that localhost:3000 pops up! See this [link](https://stackoverflow.com/questions/70374005/invalid-options-object-dev-server-has-been-initialized-using-an-options-object)

3. **Issue:** Backend won’t start up because `torchvision` module doesn’t exist
     
**Fix:** Run `pip install torchvision` in Anaconda Prompt while in the `dlplayground` conda environment. That should fix the issue!

4. **Issue:** Feedback form page doesn’t show up

**Fix:** Ask Faris for `.env` file and put that at the root of the `frontend/playground-frontend` directory