To add properties to a widget you have to add some annotation to the class that extends AbstractRubyTemplate and implements RubyRailsWidget.

The annotation class is `WidgetProperties`. There you can add a collection of `WidgetProperty`.

~~~java
@WidgetProperties(
{
    @WidgetProperty(
        key="metric1",
        description="This is a mandatory parameter",
        type=WidgetPropertyType.METRIC,
        optional=false
    ),
    @WidgetProperty(
        key="metric2",
        description="This is a mandatory parameter",
        type=WidgetPropertyType.METRIC,
        optional=false
    )
})
~~~

The property `type` describes the possible value that the widget property has. Possible types can be found on [GitHub](https://github.com/SonarSource/sonarqube/blob/b4d6096122c9a76d29f221fe50b71848b2d23605/sonar-plugin-api/src/main/java/org/sonar/api/web/WidgetPropertyType.java)