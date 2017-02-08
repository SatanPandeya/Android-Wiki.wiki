# Introduction
## The Model-View-Presenter Pattern
Architecting Clean Applications:

As mentioned in the [8thlight blog](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html), well architecture software increases [Separation of Concern](https://en.wikipedia.org/wiki/Separation_of_concerns). This can be achieved by dividing the software into different layers.

Clean Architecture approach produce the software with:
- Independent of Frameworks,
- Testable,
- Independent of UI,
- Independent of Databases,
- Independent of external storage agency 

The component of MVP Pattern:
### Model: 
The Data layer, it is data source like databases, API, files. This layer is responsible for retrieving data, listening the data change, handling business logic and inform these details to presenter.

### View: 
The UI layer, displays data received from the `Presenter`, interact with user input, shows information to the user, notifies the presenter the user's action. It likes: button click, text insertions etc.

### Presenter: 
The Presentation layer, responds to each actions performed on the UI layer, performs tasks on `Model` objects, passes the results into the `View`.  

## References:
- https://antonioleiva.com/mvp-android/
- https://www.codeproject.com/Articles/1098822/Learn-Android-MVP-Pattern-By-Example
- https://upday.github.io/blog/model-view-presenter/
- http://macoscope.com/blog/model-view-presenter-architecture-in-android-applications/