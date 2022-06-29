file\_1656476943307 \* {margin:0; padding:0; text-indent:0; } .s1 { color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 17pt; } .s2 { color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 12pt; } h1 { color: black; font-family:Georgia, serif; font-style: normal; font-weight: bold; text-decoration: none; font-size: 14pt; } .p, p { color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; margin:0pt; } h2 { color: black; font-family:Georgia, serif; font-style: normal; font-weight: bold; text-decoration: none; font-size: 12pt; } .h3, h3 { color: black; font-family:Georgia, serif; font-style: normal; font-weight: bold; text-decoration: none; font-size: 10pt; } .a { color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } .s3 { color: black; font-family:Georgia, serif; font-style: italic; font-weight: normal; text-decoration: none; font-size: 10pt; } .s4 { color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 1pt; } li {display: block; } #l1 {padding-left: 0pt;counter-reset: c1 1; } #l1> li>\*:first-child:before {counter-increment: c1; content: counter(c1, decimal)" "; color: black; font-family:Georgia, serif; font-style: normal; font-weight: bold; text-decoration: none; font-size: 14pt; } #l1> li:first-child>\*:first-child:before {counter-increment: c1 0; } #l2 {padding-left: 0pt;counter-reset: c2 1; } #l2> li>\*:first-child:before {counter-increment: c2; content: counter(c1, decimal)"."counter(c2, decimal)" "; color: black; font-family:Georgia, serif; font-style: normal; font-weight: bold; text-decoration: none; font-size: 12pt; } #l2> li:first-child>\*:first-child:before {counter-increment: c2 0; } #l3 {padding-left: 0pt;counter-reset: c3 1; } #l3> li>\*:first-child:before {counter-increment: c3; content: counter(c3, decimal)". "; color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } #l3> li:first-child>\*:first-child:before {counter-increment: c3 0; } #l4 {padding-left: 0pt;counter-reset: c3 1; } #l4> li>\*:first-child:before {counter-increment: c3; content: counter(c3, decimal)". "; color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } #l4> li:first-child>\*:first-child:before {counter-increment: c3 0; } #l5 {padding-left: 0pt;counter-reset: c4 1; } #l5> li>\*:first-child:before {counter-increment: c4; content: "("counter(c4, lower-latin)") "; color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } #l5> li:first-child>\*:first-child:before {counter-increment: c4 0; } #l6 {padding-left: 0pt;counter-reset: c3 1; } #l6> li>\*:first-child:before {counter-increment: c3; content: counter(c3, decimal)". "; color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } #l6> li:first-child>\*:first-child:before {counter-increment: c3 0; } #l7 {padding-left: 0pt;counter-reset: d1 1; } #l7> li>\*:first-child:before {counter-increment: d1; content: counter(d1, decimal)". "; color: black; font-family:PMingLiU, serif; font-style: normal; font-weight: normal; text-decoration: none; font-size: 10pt; } #l7> li:first-child>\*:first-child:before {counter-increment: d1 0; }

  

Software Engineer Code of Conduct

Data Science @ Georgia Tech — Deep Learning Playground

  

Karthik Subramanian and Faris Durrani June 2022

  

1.  Why a Code of Conduct for DLP?
    ==============================
    
    These conducts are most importantly to ensure the correctness and maintainability of our code when contributed by multiple developers of different backgrounds. Code that is developed and will be developed should be readable, expandable, and follows a common style format this Conduct delineates. Think about what would happen if we wanted a new feature for DLP tomorrow? We should set ourselves up for scalability instead of paying the price later on. Also, these conducts are widely adapted in Software Engineering teams at various companies, so part of being an effective developer involves these best practices.
    
      
    
    This Conduct complements the CODE OF CONDUCT.md available in our repo.
    
      
    
2.  Onto the Actual Ground Rules ...
    ================================
    
    1.  General
        -------
        
        General good practices when working on DLP code, extensible to many other projects.
        
        1.  ### Latest commits. Most importantly, make sure any branch you’re working on is up to date. Work on the latest commit of that branch to prevent conflicts with the branch in the origin
            
        2.  ### Superior branches. Make sure your branch is up to date with its ‘su-perior’ branch, i.e., the branch that it will make pull requests into. For example, prod-deploy is superior to main. main is superior to frontend. frontend is superior to frontend-form. Run git pull origin frontend to make sure your branch is up to date with frontend.
            
        3.  ### Use code formatters. Black or autopep8 for Python, ‘Prettier - Code formatter’ for HTML/CSS/JS. I would recommend only formatting the files you are actively working on and not any other files. Formatting changes the code and that adds to how much code we have to review
            
              
            
        4.  ### Best practices. Care must be taken to ensure best practices in all of the languages and platforms used are being followed through the practices underlined in this document in addition to any other globally-recognized common standards.
            
        5.  ### Secrets, keys, and .env files. Never push a secret or something the world is not meant to see onto GitHub. Once it is pushed into GitHub, it is almost impossible to remove it from the commit history. Store those secrets into .env files or equivalent and add those files to .gitignore to prevent them from being pushed to the world. Notify others that they need the .env files to run the code. If you are a repo admin, use Git-Guardian to scan your repos for exposed secrets. In addition, the repo admin can use GitHub Secrets to store the secrets and use the GitHub API to pull the keys securely.
            
        6.  ### Constants. Any constants used by two or more files should be stored in an independent file recognized as storing constants, e.g., constants.py.
            
        7.  ### Commits in general. Make commits anytime a reasonable change is done. Doesn’t have to be a big change. And you never want to push big single commits.
            
        8.  ### Commit messages. Short descriptive title. Additional descriptions if necessary. If there is a visual change like a new picture rendered, paste a screenshot into the commit message or conservation on GitHub.
            
              
            
            Bad Commit message: git commit -m "new feature + unit tests" Good Commit message: git commit -m "added the epoch column to dataframe returned from deep learning model"
            
        9.  ### Pull requests (PR). Going back to the previous point on Superior Branches, PRs should rarely, if ever, have any merge conflicts. You must try your best to solve the merge conflicts on your own first because you understand your code best. And you ensure there are no merge conflicts by ensuring your branch is up to date with its superior branch.
            
              
            
    2.  Frontend
        --------
        
        [The frontend part of the DLP is mostly, if not always, coded in JavaScript (JS), HTML, and CSS using ReactJS. Why ReactJS? You can read more](https://www.freecodecamp.org/news/why-use-react-for-web-development/) here, but TL;DR, it is very flexible, extensible, and has a strong base support. React uses ‘components,’ or parts of code which you can reuse and customize across. It is the definition of encapsulation and abstraction in React, and what makes it so flexible. Each component should be as atomic as possible. Just like a function.
        
          
        
        Each component acts like its own function (well, technically they are functions themselves) with its own inner mechanisms separate from other components. Familiarize yourself with components, states, props, and if necessary, useEffects
        
          
        
        to have a solid understanding of React. In line with general good coding practices, each component should be kept in its own file (unless if its a minor helper component) and kept somewhat short for maintainability.
        
          
        
        1.  ### Format the code. When coding in Visual Studio Code, you must install the extension ‘Prettier - Code formatter,’ which serves as the most recognized code formatter for HTML, CSS, and JS. After installing, run ‘Ctrl + Shift + P’ > ‘Format Document’ to automatically reformat the code. I recommend you to reformat your code after every change you make so you get used to the style standard and follow it as you code.
            
        2.  ### CSS styling. There are two general ways to implement CSS style, i.e., using an external CSS file or inline CSS styling. You may use either. While most of the current code uses inline CSS styling, I am now slightly more inclined to using external CSS for more scalable future changes.
            
        3.  ### Packages. When installing new packages via npm install myPackage, ensure the package gets saved onto the package.json file so others know what to install as well. If you were trying something but don’t end up using the package, do an npm uninstall myPackage. And about package-lock.json, you never want to touch that file. That file gets automatically generated when you do an npm install to ensure predictability on the order of installation and sub-packages to install amongst different coders. If you have not installed or uninstalled any package, and there is a change in the package-lock.json file, you can choose to or not to commit the file. My recommendation: if you have other files to commit, commit that file as well. Else, just discard the changes.
            
        4.  ### Extendability. Use easily modifiable structures like JS objects or arrays in a separate file or section to store repetitive or static data, e.g., the deep learning layers. Such structures should be easily understood and added to by the average non-technical user.
            
        5.  ### Conciseness. JS cares a lot about code conciseness and has a wide array of tools to help with that. An example would be to validate whether a variable is a non-empty array:
            
            1.  Noob code: if (myArr.length > 0) {...}
                
            2.  Advanced code: if (myArr == null && myArr.length > 0) {...}
                
            3.  Pro code: if (myArr?.length) {...}
                
        6.  ### Equality. There are very few cases where you would want to use == instead of ===. The second is stricter than the former and is what employed in other common languages.
            
        7.  const. In JS, most of your variables (including functions) should be of type const, seldom let, and never var.
            
              
            
    3.  Backend
        -------
        
        The backend part of the DLP is mostly, if not always, coded in Python.
        
          
        
        1.  ### Format the code. When coding in Visual Studio Code, you can run ‘Ctrl + Shift + P’ > ‘Format Document’ to automatically reformat the code according to autopep8 or Black formatters, both following the Python PEP8 standard. Again, I recommend you to reformat your code after every change you make so you get used to the style standard and follow it as you code.
            
        2.  ### For unit testing in Python, parameterized testing frameworks such as PyTest are strongly preferred. You can engineer a lot of test cases with very minimal writing. If there is a backend feature you are developing, please please add unit tests in the tests directory of the repo.
            
        3.  ### Python also gives you an easy way to create packages. If you want to store certain scripts that need to talk to each other a lot, put these scripts that “belong together” in a folder as a Python package (must create an init .py file in such folder for Python to recognize it as a package. See the backend directory for example)
            
        4.  ### If you have complex logic, FOR YOUR OWN SANITY, PLEASE PLEASE DO NOT dump it all in one function (sorry for the bluntness, but this misstep comes up a lot). Doing so makes the codebase harder to maintain and a pain for other developers to debug. Highly recommend creating helper functions to separate the relevant steps into modular pieces for easier debugging. Use doc strings to explain purpose of function, parameters, and return values. You want another developer to be able to understand your function. Each function should have a single purpose/responsibility
            
              
            
        5.  ### Python has a very wide developer community (it’s in the top 5 most popular programming languages for 2022). There are tons of open source libraries that people create in Python. This is both good and bad. You have something called the “paradox of choice”. For solving a problem, there could be several libraries that would do the job. You don’t want to just pick some library and call it a day. Analyze what benefits you gain and if you don’t see any gains from the library, might as well write your own custom script (e.g.: reading a csv file or some basic file parsing).
            
              
            
3.  What happens if I violate these policies?
    =========================================
    
    Depends on the severity of the violation. If you are new to “good software engineering practices” or new to “working with production code”, we’ll be a bit forgiving. We will definitely note some of these best coding practices in your pull request code reviews and offer as much help to make sure you are clarified
    
      
    
    on the expectations.
    
      
    
    However, if you aren’t showing ability to adapt and take feedback after numerous attempts, that’s gonna yield its own 1:1 meeting. If there is some sort of disrespectful, rude, profane behavior, that’s also gonna yield its own 1:1 meeting. Remember that you are working in a TEAM!! Software Engineering is seldom a one-person band.
    
      
    
4.  What is CI/CD?
    ==============
    
    For those who are new to working on software engineering projects that are “productionized”, CI/CD stands for “Continuous Integration and Continuous Deployment”. Continuous Integration is the idea of being able to incorporate new changes to working code and testing that the new changes/features allow for all previous functionality + new functionality to work properly. Continuous Deployment is about developing a pipeline for putting “newly working code with new features” into production so that other users can enjoy!
    
      
    
5.  Will I accidentally break the codebase?
    =======================================
    
    Good news is that DLP repo has some protections in place that would prevent you as the SWE from attempting to merge in code that causes the application to not work. We have a collection/suite of unit tests that are run as part of our build workflow in Github Actions.
    
      
    
    Also, branches such as frontend, backend-dev, main and prod-deploy are protected. You will be UNABLE to push stuff to these protected branches. Instead, a pull request must be made and a fellow SWE will take a look (so you know that at least a bot is not trolling you lol). Rest assured, you shouldn’t be able to “accidentally break the codebase”. We also have automated deployment to AWS that runs when we merge changes into prod-deploy (essentially a CI/CD pipeline).
    
      
    
6.  Code Reviews
    ============
    
    As mentioned earlier, certain branches are protected and when you want to merge changes, you have to make a pull request. Part of making a pull request involves requesting a code review. A code review is pretty much another fellow developer looking at your code.
    
      
    
    Code that you make a pull request with will be reviewed with the following in mind
    
    1.  Maintainability
        
          
        
    2.  Extendability/Generalizability
        
    3.  Reusability
        
    4.  Scalability
        
    5.  Good Practices with the language you are using
        
    6.  Organization of your logic + file structures
        
    
    When giving feedback on other developer’s code, make your feedback as constructive as possible. Don’t tear others down. You want to help other teammates improve on their skills and we want to create an inclusive environment where it’s okay to fail the first time, but get better incrementally.
    
      
    
7.  Reflection
    ==========
    
    While reading these policies, there might be some anxiety about these ground rules. For those whom DLP is their first collaborative Software Engineering Project, you have been chosen to be part of this team due to your awesome potential to learn new things and solve a challenging and impactful problem. Give yourself a pat on the back first.
    
      
    
    To make sure that you are setup for success and make you a highly effective software engineer, being able to follow these best practices will allow you to write good, maintainable, readable, working, and extendable code. Please please ask for help if you are stuck on accomplishing your task/deliverables. Showing us what you have tried and explaining your understanding would make it easier for us to guide you.
    
      
    
8.  Signature
    =========
    

Once you have read this agreement in its entirety, please sign this agreement. If you have any questions, concerns, objections, or additions to these policies, please contact the Project Lead of the DLP Team. We’re all ears!

  

### DLP reserves the right to amend the Code of Conduct as needed.

  

First Name Last Name

  

Signature Date