# Principles of good app design
Your app is in mercy of Android OS and your users:
Android OS may decide to kill your app to make space for other active apps, the user might minimise, kill your app. This means you should really think about how you are going to store data and your components should be developed in a way that they are independent from each other. You need to always **remember** this, because the environment is not in your control, so your app should be able to deal with any of the situations above.


## Seperation of concerns
It's easy to mistakingly write all your code in an activity or a fragment, seperation of concerns priciple attepts to do the opposite, to have independant and smaller components. Activities and Fragments are meant to be used to represent data and deal with Android OS state changes.

You can designn you app following this principle by encapsulating information inside a section of code with a well-defined interface. Encapsulation is a means of information hiding. In Android we use Layered design in information systems. This means seperating apps into (e.g., presentation layer, business logic layer, data access layer, persistence layer).

To acheive this seperation we develop models for dealing with data seperated from UI components, this means if anything happens to the app, the data stays safe.
Data models should also be able to deal with unrelaiable internet connection.       



## Dependency injection best practices
