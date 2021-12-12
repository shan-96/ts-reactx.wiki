## Automatic Dependency Detection

As all Observables have a getter or accessor when fetching their value, every Computed upon execution registers itself on the global scope and when an Observable is accessed it adds itself to the list of dependencies.

Computations execute once to start with. This is necessary to establish the dependencies so that whenever the observables update the computeds execute again. When the computed executes the passed-in function it will be calling getters on the Observable creating subscriptions. When the Observable updates it will notify its subscribers and the Computed will execute again.
