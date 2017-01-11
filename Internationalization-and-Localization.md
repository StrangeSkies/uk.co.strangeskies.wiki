A simple internationalization and configuration strategy is provided via the `uk.co.strangeskies.text` library bundle. This library is designed to overcome some problems which are typical of such systems.

##Providers

Developers of internationalized bundles and applications need only specify one or more simple Java *"properties interfaces"* whose methods correspond to properties, their signatures indicating the type of localized content which should be available. The system will automatically provide an implementation of this interface at runtime which defers method invocations to an appropriate [resource resolution](#resource-resolution) strategy.

When using the default resource strategy, providers of localized content then only need to make a `.properties` file available on the same class loader as the interface it corresponds to. File names should be modified as per the `ResourceBundle` rules for resolving resources according to locale. In an OSGi application there are some simple [caveats and augmentations](osgi-and-eclipse-support).

A typical properties interface may looks something like the following:

    package foo.bar;
    
    import uk.co.strangeskies.text.properties.Localized;
    import uk.co.strangeskies.text.properties.Properties;
    
    public interface MyApplicationProperties extends Properties<MyApplicationProperties> {
    	Localized<String> applicationTitle();
    
    	Localized<String> welcomeMessage(String userName);
    
    	Localized<String> goodbyeMessage(String userName);
    
    	LocalDate copyrightYear();
    
    	String companyName();
    }

The only restriction on the class is that it extends the `Properties` interface.

No [configuration annotations](#configuration) are present in this example, so the default resource strategy configuration is used. This means that the root locale resource should be placed at `foo/bar/MyApplication.properties` and contain the following entries:

    MyApplication/applicationTitle = My Application Title
    MyApplication/welcomeMessage = Hello, %s!
    MyApplication/goodbyeMessage = See you soon, %s.
    MyApplication/companyName = FooBar

(Here the word `Properties` is stripped from the end of the class name. If the class name does not end with this string it will be left as is.)

The `Localized` class described in more detail in the [next section](#consumers), but essentially marks the property as localizable. In this example, the company does not consider it's name to be internationalizable content and so it is a plain string.

The copyright year is also not localized and so the date will be parsed only from its entry in the root locale properties file. For methods which return objects of different types, it may be necessary to attach a [custom parser](#custom-parsing) to the [property loader](#consumers) used to instantiate the interface.

##Consumers

Consumers obtain usable instances of a properties interface via implementations of `uk.co.strangeskies.text.properties.PropertyLoader`, which can be instantiated via static methods on the interface or consumed as a service in OSGi. A property loader has a locale attached to it which may change depending on the implementation.

The `PropertyLoader.getProperties` method then reflectively defines an implementation for the interface and returns an instantiation.

The `Properties` class, which all properties interfaces extend, is observable over itself and notifies observers every time the locale is changed.

The generic `Localized` class is parameterized with the type of the property to localize. It is observable over the localized value, which is loaded and parsed each time the locale changes. It is also possible to request the value for any other locale than the current one via the interface.

Method invocation arguments are interpreted according to the parser type. For String properties they are simply substituted according to the `String.format(String, Object[])` method.

For the above example this would give the following results:

    MyApplicationProperties props = PropertyLoader.getDefaultProperties(MyApplicationProperties.class); // a convenience method
    System.out.println(props.welcomeMessage("John")); // Hello, John!

##Resource Resolution



##Configuration

###Refactoring



###Immutable



###Dynamic


###OSGi and Eclipse Support

Attaching extra localizations in an OSGi application then typically involves attaching fragment bundles to the bundle containing the root locale `.properties` file.

###Custom Parsing