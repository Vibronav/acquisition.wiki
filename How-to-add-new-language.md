# About
Acquisition app supports multiple languages. To be able to do that we used React-intl https://formatjs.io/docs/getting-started/installation/. To simplify to add new language all you need to do is 2 steps

## Step 1 Add json
Intl can read a language from json data. We provide so called dictionary where we specified the id for text we want to dispaly on our app. Jsons are located in Frontend app (below tree where to finde them). 
Beware if you do not specifed all values for ids that are used in app it will show string value of the id in this place.
```bash
vibronav_acqusition/front_app/
├─——— src/
│    └—— languages/         # stores all jsons
│        └—— en.json
```
## Step 2 Add language to app
After adding json you should update the language list. In App.jsx file you can find the object resposible for languages simply specify the id of your new language (it would be good if it was an international language identifier, e.g. en because language is set based on browser language) and your are done! Enjoy new language