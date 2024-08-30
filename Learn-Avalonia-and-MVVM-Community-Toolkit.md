# Learning notes

## Computed reactive value: MultiBinding

* <https://docs.avaloniaui.net/docs/reference/built-in-data-binding-converters>
* <https://docs.avaloniaui.net/docs/concepts/markupextensions>

### Computed property in ViewModel

```C#
[ObservableProperty]
[NotifyPropertyChangedFor(nameof(LoadingLabel))]
private bool isLoadingTranactions = true;
public string LoadingLabel => IsLoadingTranactions ? "Loading..." : "Loaded";
```

### Built-in converter for simple computed value in Axaml

```xml
<Panel>
  <ListBox ItemsSource="{Binding Items}"/>
  <TextBlock IsVisible="{Binding !Items.Count}">No results found</TextBlock>
</Panel>

<TextBlock Text="{Binding MyText}"
           IsVisible="{Binding MyText, 
                       Converter={x:Static StringConverters.IsNotNullOrEmpty}}"/>
<ContentControl Content="{Binding MyContent}"
                IsVisible="{Binding MyContent, 
                            Converter={x:Static ObjectConverters.IsNotNull}}"/>
```

## ObservableRecipient


### Basic usage

```C#
var recipient = "Hiep";
IMessenger messenger = WeakReferenceMessenger.Default;
messenger.Register(recipient, new MessageHandler<object, string>((recip, message) =>
{
    testOutput.WriteLine($"Recipient '{recip}' received message: '{message}'");
}));
messenger.Register(new StringRecipient(testOutput), "min");

messenger.Send("hi"); /* Recipient 'Hiep' received message: 'hi'*/
messenger.Send("toto", "min"); /* 'String Recipient' received message: 'toto' */

internal class StringRecipient(ITestOutputHelper testOutput) : IRecipient<string>
{
    public void Receive(string message)
    {
        testOutput.WriteLine($"'String Recipient' received message: '{message}'");
    }
}
```

### Broadcast property changed

```C#
public partial class MainViewModel : ObservableRecipient
{
    [ObservableProperty]
    [NotifyPropertyChangedRecipients] //call Broadcast() the PropertyChangedMessage
    private bool isLoadingTranactions = true;
}

public partial class StatusBarViewModel : ObservableRecipient, IRecipient<PropertyChangedMessage<bool>>
{
    public StatusBarViewModel()
    {
        IsActive = true; //call this.Messenger.RegisterAll(this)
    }
    public void Receive(PropertyChangedMessage<bool> message)
    {
        /*
        Sender: MainViewModel object,
        OldValue: false
        NewValue: true
        PropertyName: IsLoadingTranactions
        */
        Console.WriteLine(message);
    }
}
```

### Create Observable from Messenger

```C#
IMessenger messenger = new StrongReferenceMessenger()
IMessenger messenger = new WeakReferenceMessenger()
IObservable<MessageA> observable = messenger.CreateObservable<MessageA>(/*token*/);
List<MessageA> messages = new();
IDisposable disposable = observable.Subscribe(messages.Add);
MessageA message1 = new();
_ = messenger.Send(message1/*, token*/);
CollectionAssert.AreEqual(messages, new[] { message1 });
```

## ContentPresenter == slot

## ViewModel first
<https://github.com/AvaloniaUI/Avalonia.Samples/issues/43#issuecomment-2322595654>

## Awesome avalonia
<https://github.com/AvaloniaCommunity/awesome-avalonia>
