A simple internationalization and configuration strategy is provided via the `uk.co.strangeskies.text` library bundle. This library is designed to overcome some problems which are typical of such systems.

##Providers

Developers of internationalized bundles and applications need only specify one or more simple Java interfaces whose method signatures indicate the type of localized content which should be available. The system will automatically provide an implementation of this interface at runtime which defers method invocations to an appropriate [resource resolution](#resource-resolution) strategy.

When using the default resource strategy, providers of localized content then only need to make a `.properties` file available on the class path, named as per the `ResourceBundle` rules for resolving resources according to locale. Attaching extra localizations in an OSGi application then typically involves attaching fragment bundles to the bundle containing the root locale `.properties` file.

A typical properties interface may looks something like the following:

    package foo.bar;
    
    import uk.co.strangeskies.text.properties.Localized;
    import uk.co.strangeskies.text.properties.Properties;
    
    public interface MyApplicationProperties extends Properties<MyApplicationProperties> {
    	Localized<String> applicationTitle();
    
    	Localized<String> welcomeMessage(String userName);
    
    	Localized<String> goodbyeMessage(String userName);
    
    	String companyName();
    }

No [configuration annotations](#configuration) are present, so the default resource strategy configuration is used. This means that the root locale resource should be placed at `foo/bar/MyApplication.properties` and contain the following entries:

    MyApplication/applicationTitle = My Application Title
    MyApplication/welcomeMessage = Hello, %s!
    MyApplication/goodbyeMessage = See you soon, %s.
    MyApplication/companyName = FooBar

(Here the word `Properties` is stripped from the end of the class name. If the class name does not end with this string it will be left as is.)

##Consumers

##Resource Resolution



##Configuration

###Refactoring



###Immutable



###Dynamic


###OSGi and Eclipse Support

###Custom Parsing