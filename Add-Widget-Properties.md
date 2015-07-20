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