# Introduction
## The Model-View-Presenter Pattern
Architecting Clean Applications:

As mentioned in the [8thlight blog](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html), well architecture software increases [Separation of Concern](https://en.wikipedia.org/wiki/Separation_of_concerns). This can be achieved by dividing the software into different layers.
![MVP Clean Architecture Seperation of Responsibility](http://cdn.macoscope.com/blog/wp-content/uploads/2015/12/clean_arch.png)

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

![MVP Image](http://www.goxuni.com/wp-content/uploads/2016/05/MVP1.png)

## Difference between Model-View-Presenter and Model-View-Controller
The MVP Pattern is based on MVC pattern. The Presenter and Controller have the similar role. Both are responsible for communication between `Model` and `View`. The Controller doesn't manage the `Model` and `View` as strictly as Presenter does.
![MVPMVC](https://cms-assets.tutsplus.com/uploads/users/1308/posts/26162/image/MVC_MVP.png)

In MVC Pattern, `View` can directly retrieve data from `Model`. In MVP Pattern, `View` is completely passive and data has been delivered via `Presenter`.Controllers in MVC can also be shared between multiple Views. In MVP, the View and the Presenter have a one-to-one relationship, therefore, the Presenter is tied to one View.
- In MVP, the View cannot access the Model.
- The Presenter is tied to a single View.
- The View is completely passive in the MVP pattern. 

## Example:
This is an simple implementation, for Login in an App: [Login-MVP-Test](https://github.com/SatanPandeya/Login-MVP-Test)
## References:
- https://antonioleiva.com/mvp-android/
- https://code.tutsplus.com/tutorials/an-introduction-to-model-view-presenter-on-android--cms-26162 
- https://upday.github.io/blog/model-view-presenter/
- http://macoscope.com/blog/model-view-presenter-architecture-in-android-applications/
- http://www.goxuni.com/wp-content/uploads/2016/05/MVP1.png