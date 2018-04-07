GIN (GWT INjection) brings automatic dependency injection to [GWT Project](http://www.gwtproject.org/) client-side code. GIN is built on top of [Guice](https://github.com/google/guice) and uses (a subset of) Guice's binding language. (See [Guice Compatibility](./Guice-Compatibility) for details.) By using GWT's compile-time `Generator` support, GIN has little-to-no runtime overhead compared to manual DI.

GIN 2.1.2 requires GWT 2.5+ and Guice 3.0.

## Status ##
GIN is substantially feature-complete, well-tested, and in production use by many teams at Google. GIN 2.1.2 was released in November 2013. You can [download](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/google-gin/gin-2.1.2.zip) the release, check out the [source](https://github.com/gwtplus/google-gin) and build (`mvnw package`) or add a [dependency](http://search.maven.org/#artifactdetails%7Ccom.google.gwt.inject%7Cgin%7C2.1.2%7Cjar) if you use maven.

## Getting started ##
Want to get started using GIN? Take a look at the [Gin Tutorial](./Gin-Tutorial) and see the [code samples](https://github.com/gwtplus/google-gin/tree/master/src/it/) and demos: [simple](http://gwtplus.github.io/google-gin/demos/simple/), [HigherLower](http://gwtplus.github.io/google-gin/demos/HigherLower/)

