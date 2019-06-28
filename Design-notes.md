# Design notes on Java interfaces

## Why `Optional<T>` constructs are not used

For each property, ISO 19111 and 19115 standards specifies if the property is optional, mandatory or conditional. Since Java 8, optional properties of type `T` could be represented by `Optional<T>` return type in the signature of getter methods. However GeoAPI currently does not use this construct for the following reasons:

* Backward compatibility with GeoAPI 3.0, which was defined before Java 8.
* The getter methods in `org.opengis.metadata` packages can be used with the JavaBeans pattern. While GeoAPI does not define the corresponding setter methods (this is left to implementors), the interfaces was designed with that pattern in mind. JavaBeans require getter return type to be the same than setter argument type.
* Frameworks like JAXB depend on above-cited JavaBeans pattern and are not (at the time of writing) compatible with `Optional`.
* ISO specifications also have a "conditional" obligation level, which sit between "mandatory" and "optional". While we can map "mandatory" to `T` and "optional" to `Optional<T>`, the "conditional" properties are in a gray area for which we have no clear pattern to apply.
* Obligation level sometime change between different versions of ISO standards. If getter return types reflect obligation levels, this add one more risk of incompatible changes in future GeoAPI versions.
* Covariance like `Optional<? extends T>` makes optional verbose, while a plain `T` return type is implicitly covariant.
