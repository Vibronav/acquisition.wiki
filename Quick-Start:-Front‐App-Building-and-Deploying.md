This page details the structure and functionality of the front-end application built with React and Vite.

## Front-app Structure
```bash

vibronav_acqusition/front_app/
├─——— src/
│    ├── App.jsx        # main appilcation file, used to render pages
│    ├── theme.js       # css styling (themes light and dark)
│    ├── languages/     # stores language version files, contains all the "text" content of the website
│    ├── components/    # stores all .jsx components used to build pages
│    └—— pages/         # stores app pages 
│        ├── Acquisition.jsx  
│        └—— ConfigChange.jsx
│
└─——— dist/     # stores deployed app that contain of .js .html and .css file

```

## Running the app

To run just the front-end application go to the `front_app` directory and run 
``` bash
pnpm install
pnpm start
```
👉 The front end application will return an error if the flask backend is not running. 

👉 Running the backend not as a deployed python package requires imports without known parent package. In `webserver.py` and `comm.py` remove the dot (.) character from before the imports example:
```
from .comm import sth
```
Replace with
```
from comm import sth
```
👉 To start the backend server in a separate terminal run `python webserver.py`.


## Deploying Front-App

To build and deploy the front-end application go to the `front_app` directory and run 
``` bash
pnpm build
```
The `dist` directory should contain newly created files (the previous deployment files will be overwritten). 
