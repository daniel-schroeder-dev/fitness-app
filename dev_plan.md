# Development Plan

Build the frontend first. Get it working without a real backend. Then, build out the backend. Finally, deploy. In later revisions, we can add a framework, different backend, etc. Work in sprints so you don't lose ground studying things for work. Allow yourself all of August to work on the app, and wrap it up by September in favor of studying something else for awhile. Pick it back up in October. One month on, one off. 

## Tech Stack

### Frontend

No frameworks. Vanilla HTML/CSS/JavaScript. 

I would like to utilize the following concepts:
- CSS Grid/Flexbox
    - Grid
        - https://css-tricks.com/snippets/css/complete-guide-grid/
        - https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
        - https://web.dev/learn/css/grid
    - Flexbox
        - https://css-tricks.com/snippets/css/a-guide-to-flexbox/
        - https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox
        - https://web.dev/learn/css/flexbox
- Web Components 
    - https://developer.mozilla.org/en-US/docs/Web/API/Web_components
    - https://learn-wcs.com/
    - https://web.dev/articles/web-components
    - https://css-tricks.com/styling-a-web-component/
    - https://javascript.info/web-components
- OOP In JavaScript
    - Use the new `class` keyword here, not the older syntax. 
    - https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Object_basics
    - https://javascript.info/object-basics
    - https://web.dev/learn/javascript/objects?continue=https%3A%2F%2Fweb.dev%2Flearn%2Fjavascript%23article-https%3A%2F%2Fweb.dev%2Flearn%2Fjavascript%2Fobjects
    - https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects
    - https://javascript.info/prototypes
    - https://javascript.info/classes
    - https://web.dev/learn/javascript/classes
- Fetch API
    - https://web.dev/articles/introduction-to-fetch
    - https://javascript.info/network

For design, use some sort of LLM to prompt it and either have it generate images or figma files for you to work from.

### Backend

Light framework for the server. No ORM. Keep it simple. Code most logic in USPs in the DB like you do at work.

- Python for the server
    - Flask
        - Books
            - Mastering Flask Web and API Development
        - Websites
            - https://www.fullstackpython.com/flask.html 
            - https://flask.palletsprojects.com/en/stable/
- SQL Server for DB
- Docker for containerization
    - https://www.digitalocean.com/community/tutorials/how-to-build-and-deploy-a-flask-application-using-docker-on-ubuntu-20-04
    - https://www.freecodecamp.org/news/how-to-dockerize-a-flask-app/
    - https://blog.logrocket.com/build-deploy-flask-app-using-docker/
    - https://dev.to/sre_panchanan/how-to-dockerize-a-flask-application-4mi