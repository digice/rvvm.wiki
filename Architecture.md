# Routing #

All navigation in the application is handled by **routers**. A **router** is a simple class that conforms to the protocol [`NavigationRouter`](https://github.com/digice/rvvm/blob/master/RVVM/Global/NavigationRouter.swift), and which encapsulates all of the navigation tasks for a particular module.

_For example, if a button will save data to disk and transition to a new view, the viewModel should contain a method that will perform the task of saving the data, and if all went well, then forward the navigation task to the router. The router then forwards the task to the parent module's router._

There are three main advantages to using routers:
1. They decouple modules from one other, making them easier to isolate, reuse, and test.
2. They abstract navigation tasks away from other logic, promoting the single responsibility principle, which makes code easier to read, test, and maintain.
3. They enable dynamic navigation based on runtime conditions, which makes modules more robust, scaleable and testable.

_When designing routers, it is important to take these advantages into consideration_

### The RootRouter Instance ###

The root module (i.e. the main module of the application) contains the instance of [`RootRouter`](https://github.com/digice/rvvm/blob/master/RVVM/Scenes/RootRouter.swift), which is instantiated by the `AppDelegate` and stays alive as long as the `UIApplication` object is alive. It does not conform to the `NavigationRouter` protocol. If the `RootRouter` is designated to be a singleton, it should never be accessed through the `sharedInstance` property other than in the `AppDelegate`, which should then pass it directly to its submodules routers.

The `RootRouter` consolidates all navigation tasks into methods that will each assemble a module and present the module's view on the window's rootViewController.

### Module Routers ###

Each module has a router conforming to the [`NavigationRouter`](https://github.com/digice/rvvm/blob/master/RVVM/Global/NavigationRouter.swift) protocol, which declares a factory method to initialize viewControllers with expected dependencies. As declared by the protocol this is a static method with the instance of `RootRouter` passed in. It should have the following signature: 

```Swift
static func viewController(
    rootRouter: RootRouter
) -> <#module#>ViewController
```

- The method should create an instance of itself and initialize a viewModel, injecting a router instance as a dependency. i.e.

`let model = <#module#>ViewModel(router: <#module#>Router(rootRouter: rootRouter))`

_NOTE: If any additional model layers are required, such as a data layer, a storage layer and/or a network connection layer, they should be injected here as well._

- The viewController can then be initialized with the viewModel instance, i.e.

`let controller = <#module#>ViewController(viewModel: model)`

- Finally return the viewController with:

`return controller`

### Dependency Graph ###

_The dependency graph for a RVVM module is as follows:_

- The module router maintains a strong reference to the RootRouter.
- The viewModel maintains a strong reference to the router.
- The viewController maintains a strong reference to the viewModel, and to any subviews that can trigger navigation.

Any references that don't adhere to this flow should be stored/accessed by defining a protocol and setting the reference as a delegate. For example, the router could store a weak reference to the viewModel if it needs to notify the model of navigation events by declaring the `protocol <#module#>RouterDelegate: class`. In the router, add a property `weak delegate: <#module#>RouterDelegate?` and the viewModel could then adopt this protocol and set itself as the `delegate` property of the router to receive messages.

