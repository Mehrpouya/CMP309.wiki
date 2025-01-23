Main Android app components are [Activities](#Activities), Fragments, Services, Content providers and Broadcast receivers
Components need access to resources such as sensors, internet and other features and that access can be organised through your [#Manifest](App manifest) file. 
# <a name="Activities"></a> Activities
# Fragments
# Services
# Content providers
# Broadcast receivers
# <a name="Manifest"></a> Manifest
Manifest file is an agreement between developers (you) and Android OS on how your app is going to behave and settle into user's overall mobile experience. 

## Mercy! 
You app is in mercy of Android OS and your users:, Android OS may decide to kill your app to make space for other active apps, the user might minimise, kill your app. This means you should really think about how you are going to store data and your components should be developed in a way that they are independent from each other. You need to always remember this, because the environment is not in your control, so your app should be able to deal with any of the situations above. 