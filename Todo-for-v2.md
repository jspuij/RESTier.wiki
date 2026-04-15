* ~~Remove Dependency on netstandard, old Entity framework~~.
* Rethink the DI stuff
  * ~~Remove ContainerBuilder~~
  * ~~Remove ServiceProvider~~.
* Fix ConventionModelBuilder
* ~~Remove regions~~.
* Remove the QueryHandler and SubmitHandler from ApiBase.
* ~~Remove the PropertyBag nonsense~~
* ~~Remove ASP.NET projects~~.
* ~~Move content of shared projects to AspNetCore projects.~~
* ~~Remove reference to Ben's unmaintained libraries~~
* Migrate Breakdance stuff / unuse to remove dependency on brakedance and make test projects more stand alone.
* ~~Make the project more extensible by implementing a decent chain of responsibility pattern with interfaces~~.
* Fix validation to work with other methods of validation.
* Expand authorization with more context on the Can* Methods.


I suspect the batch handler is incorrect in two ways:
* It does not allow to mix / delegate Restier / non restier Batch operations (e.g. to custom Odata controllers)
* Operations are not handled by Restier at all it seems.
* Concurrency together with references does not work.
* https://www.odata.org/documentation/odata-version-2-0/batch-processing/ Exceptions not OK