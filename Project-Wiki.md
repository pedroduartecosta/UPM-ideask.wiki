### Git:
- Master branch is blocked, so only pull requests to master and the most be review by someone else before being able to merge, anyone can review, it's just a good practice we can say in the report, it will look good. No develop branch, master is our develop in this work since it's to short to have releases.

### Framework:
- First time (inside the project folder):
   - npm install sails -g
   - npm install
- Next times to run:
   - sails lift

- Config folder, has the configs for the project and an env folder, with different configs for dev/testing and production. We have to databases already set, so you can run tests and development at ease, and we have a production db which is the one on: ideas.herokuapp.com so we can present with proper data. There should be no need to do anything in the config, everything should be working.

- **BACKEND:** sails has automatic generators for new models and controllers (https://sailsjs.com/documentation/reference/command-line-interface/sails-generate). The model is what specifies what are the attributes of an idea or project and it's restrictions. The controller is what adds information to views. Controllers can either display a view or be the endpoint for an api (respective examples: view-edit-projfile and update-profile).

- **Routes:** the application's routes are located in configs/routes.js, here you have the rest routes for either displaying a page or calling an API. So after creating the controller you add the respective route in this file.

- **FRONTEND:** The idea is that the guys doing frontend, just need to go to the folder views and edit the pages there. They are basically html (with bootstrap already imported, so you can just call the classes). The idea is that the guys doing backend create a basic html page which performs the required actions, for example, the form for creating an idea and the frontend guys just edit afterwards and just work with html and the bootstrap classes to achieve the specified result in the views.

**Work Methodology:**
In order for everyone to coordinate easily, I would propose that as soon as the backend guys finish something alert the frontend guys to improve the page. If the backend guys are taking too long, the backend guys can design the pages inside the views folder with the html structure they want the backend guys will easily later integrate with their backend.
