Annotating a class generates two files `Bundler` and `MyActivityBundler` and the `MyActivityBundler` has three internal classes. `Builder`, `Parser`, `Keys`. 

## Classes

### Keys
`Keys` is an interface containing the intent key constants. This class can come in handy if for some reason the keys are to be obtained. According to 'Effect Java' it'd be a better idea to use a non-instantiable final class instead of an interface, so that might change in future but that won't effect the users.

### Builder
When `Bundler.myActivity(...)` is called a `MyActivityBundler.Builder` object is returned. The `Builder` is primarily a `Bundle` builder. It has an empty private constructor. All the `@Arg` fields have a corresponding field in the `Builder`. Primitive values are boxed. The `bundle()` method creates a new bundle and puts all the non-null fields of the `Builder` into it. If the `Builder` corresponds to an `Activity` or `Service` it has the additional methods: `intent(Context context)` (gives the intent to start the activity/service), `start(Context context)` (starts the activity/service). If the `Builder` corresponds to a `Fragment` an additional method `create()` is generated. If the `Builder` corresponds to any object other than these only `bundle()` method is generated.

### Parser
`Parser` as the name suggest parses a given `Bundle`. Each of the `@Arg` field has two corresponding methods `hasArg()`, `arg(defaultVal)`. For example `@Arg long id` results in two generated methods: `hasId()` and `id(defaulVal)`. This also has an `into(MyActivity myActivity)` method. This method injects the values from `bundle` into `myActivity`. To get a handle of the parser use `MyActivityBundler.parse(Bundle bundle)`. If the provided bundle is null then the `isNull()` value of the parser returns `true`. 

## Methods
The class `MyActivityBundler` has some additional methods that are helpful. More methods to facilitate intent handling are also generated. The following are the other methods:

### `saveState(MyActivity myActivity, Bundle bundle)`
This method puts all the `@State` fields into the `bundle` and returns it. The keys are simple the name of the field. Not even constants are generated currently for the keys.

### `restoreState(MyActivity myActivity, Bundle bundle)`
This method gets the bundle extras and sets them to the fields in `myActivity`

### `build()`
Returns a new instance of `Builder`

### `parse(Bundle bundle)`
Returns a new instance of `Parser` which is backed by the given `bundle`

## Bundler class

### `inject()` methods
`Parser` primarily deal with bundles. To use with intents some wrapper methods are needed. The `inject()` methods generated in `Bundler` class do this. 

* For Activities the method generated is: `inject(MyActivity myActivity)`, it gets the intent by using `myActivity.getIntent()` and then gets it's extras by `intent.getExtras()` and passes it to `Parser` class and calls it's `into(myActivity)` method. 

* For Services the method is `inject(MyService myService, Intent intent)`. The process is similar as above

* For fragments the method is `inject(MyFragment myFragment)`. Uses `myFragment.getArguments()` and injects them into `myFragment` using the parser class

* For objects that do not fall in the above category, the method is: `inject(MyObject myObject, Bundle bundle)`

### `saveState(MyActivity myActivity, Bundle bundle)`
Simply returns `MyActivityBundler.saveState(myActivity, bundle)`. It's the same for any type of object: activity, fragment, service or any other object

### `restoreState(MyActivity myActivity, Bundle bundle)`
Calls MyActivityBundler.restoreState(myActivity, bundle)

### The builder method
This is the method used to get a handle to the builder. The name of the method is name of the class with first letter lower cased (`MyActivity` leads to a method `myActivity(...)`) or a custom name specified via `bundlerMethod` argument of `@RequireBundler`. The arguments to the method are all the 'required' fields in the order they are declared inside a class. For example:

```java
@RequireBundler
public class Companion {
  @Arg long id;
  @Arg String name;
  @Arg @Required(false) String extra;
}
```

The above code leads to a bundler method: `companion(long id, String name)`. This instantiates the `Builder` and sets `id` and `name` to the given values and returns the `Builder`.
