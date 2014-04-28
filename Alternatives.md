### Manual Implementation

Manual implementation is a possibility, though not a great one. The code can use expression lambdas to look like this:

    private int _myValue;
    public int MyValue
    {
        get { return _myValue; }
        set
        {
            _myValue = value;
            OnPropertyChanged();
            OnPropertyChanged(() => MyCalculatedValue);
        }
    }

    public int MyCalculatedValue
    {
        get { return MyValue * 2; }
    }

However, this is not maintainable. The core problem is that the calculation of `MyCalculatedValue` and the declaration of the dependency are far apart, in different properties. As the calculations change and grow more complex, eventually the dependencies will not be correct.

### Dependency Mapping Dictionaries

You can also define a property dependency mapping dictionary in code, as [this StackOverflow answer](http://stackoverflow.com/a/4596666/263693) suggests. A concrete implementation is available [in a Code Project article](http://www.codeproject.com/Articles/375192/WPF-The-calculated-property-dependency-problem). This solution makes the properties look like:

    private int _myValue;
    public int MyValue
    {
        get { return _myValue; }
        set { _myValue = value; OnPropertyChanged(); }
    }

    [DependentOn("MyValue")]
    public int MyCalculatedValue
    {
        get { return MyValue * 2; }
    }

This solution moves the dependency declaration near the actual dependency, so it's a great step in the right direction. Unfortunately, lambdas cannot be used in attributes, so this solution is forced to use magic strings for all the dependency properties. Also, it's not possible to have a dependency across different ViewModel instances; a parent or child ViewModel cannot depend on the other's properties. It would be possible but difficult to extend the attribute solution to support property paths in addition to simple property names.

### ReactiveUI

RxUI has support for declaring dependencies in a slightly roundabout way: it can treat `PropertyChanged` events as observables, and use observables to drive calculated properties (including `PropertyChanged`). The RxUI code looks like this:

    public class MyViewModel : ReactiveObject
    {
        private int _myValue;
        public int MyValue
        {
            get { return _myValue; }
            set { this.RaiseAndSetIfChanged(ref _myValue, value); }
        }

        private readonly ObservableAsPropertyHelper<int> _myCalculatedValue;
        public int MyCalculatedValue
        {
            get { return _myCalculatedValue.Value; }
        }

        public MyViewModel()
        {
            _myCalculatedValue = this.ObservableForProperty(vm => vm.MyValue, skipInitial: false)
                .Select(x => x.Value * 2)
                .ToProperty(this, vm => vm.MyCalculatedValue);
        }
    }

This example derives from `ReactiveObject`, but there are ways to use your own VM base class.

This approach is pretty good; it declares the dependencies close to the calculation delegate, and avoids magic strings. It does force the dependencies and calcualtions to be defined in the constructor, which can be a bit unweildly, and Rx has a learning curve most developers haven't crossed yet. But I do like what RxUI tries to do.

### MvvmNotificationChainer

After I published this library, my friend Phil Chuang pointed out that he had written something similar: [MvvmNotificationChainer](https://github.com/philchuang/MvvmNotificationChainer).

His library uses more fluent method names:

    private int _myValue;
    public int MyValue
    {
        get { return _myValue; }
        set
        {
            _myValue = value;
            OnPropertyChanged();
        }
    }

    public int MyCalculatedValue
    {
        get
        {
            _chainManager.CreateOrGet().Configure(cn =>
                cn.On(() => MyValue)
                .Finish());

            return MyValue * 2;
        }
    }

    private readonly NotificationChainManager _chainManager = new NotificationChainManager();

    public MyViewModel()
    {
        _chainManager.Observe(this);
        _chainManager.AddDefaultCall((sender, notifyingProperty, dependentProperty) => OnPropertyChanged(dependentProperty));
    }

The `Configure` logic is skipped after `Finish` is invoked, so the actual defining of the dependencies is only done on the first call. I haven't played with this yet, but it looks like it follows some of the same goals as CalculatedProperties: namely, it can work with any framework, and the calculation (with dependencies) is defined in the actual property getter. The main differences appear to be that MvvmNotificationChainer does work by reacting to `PropertyChanged` notifications, and that CalculatedProperties detects dependencies automatically; there are advantages and disadvantages both ways.

### PDFx (Property Dependency Framework)

MvvmNotificationChainer uses a similar conceptual structure and fluent syntax as [PDFx](https://pdfx.codeplex.com/) - which apparently does not have a NuGet package?

### UpdateControls

A more exhaustive solution is [UpdateControls](http://updatecontrols.net/cs/). The problem with UpdateControls is that each ViewModel is all-or-nothing; if your type implements `INotifyPropertyChanged` then you have to raise it yourself for all your properties. Also, UpdateControls will wrap your actual ViewModel within a data-bindable wrapper that is actually bound to the View. Finally, UpdateControls tries too hard to be a comprehensive MVVM framework; I just want a little library that can work with any framework, and allow me to gradually transition.