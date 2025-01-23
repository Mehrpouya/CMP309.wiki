# Principles of good app design
Your app is in mercy of Android OS and your users:
Android OS may decide to kill your app to make space for other active apps, the user might minimise, kill your app. This means you should really think about how you are going to store data and your components should be developed in a way that they are independent from each other. You need to always **remember** this, because the environment is not in your control, so your app should be able to deal with any of the situations above.


## Single Source of Truth
To protect your data, you create a separate layer to deal with all data retrieval and changes.
This means, each app will have at least two layers <img src="/images/SimpleAppLayers.png" alt="Simple App Diagram" width="200"/>
[[/images/SimpleAppLayers.png|Simple App Diagram]]
