Showing a content dialog can be performed in either of two ways, either by explicit specifying the dialog type or by implicit using the dialog type locator. Both concepts and the difference in usage is described below.

### Explicit dialog type syntax
The most straight forward syntax to use is the explicit syntax where the generic method `ShowContentDialogAsync<T>` shows a content dialog of the type `T`. The MVVM purists are most certainly appalled by the fact that the view type is defined in the view model. For them there is the implicit syntax and the dialog type locator.

### Implicit dialog type syntax and the dialog type locator
Specifying a dialog type in a view model might either be unwanted or impossible in certain situations, thus the framework supports opening a content dialog without specifying the dialog type. `IDialogService.ShowContentDialogAsync` is the non-generic method where the dialog type isn't specified in the method call. However, `IDialogService` still has to know the dialog type in order to create and open the dialog. This is where the concept of a _dialog type locator_ comes into play.

A dialog type locator is a function of type `Func<INotifyPropertyChanged, Type>` capable of resolving a dialog type based on a specified view model. The implementation of `DialogService` comes with a default dialog type locator that uses a common naming convention used in a multitude of articles and code samples regarding the MVVM pattern. The convention states that if the name of the view model is `MyNamespace.ViewModels.MyDialogViewModel` then the name of the content dialog is `MyNamespace.Views.MyDialog`. If this convention doesn't fit your code structure the default locator can be overridden by specifying your own implementation in the constructor of `DialogService`.

### Showing a content dialog using explicit dialog type syntax
To show a content dialog using explicit dialog type syntax call `IDialogService.ShowContentDialogAsync<T>` from the view model.

```c#
public class MainPageViewModel : INotifyPropertyChanged
{
    private readonly IDialogService dialogService;

    public MainPageViewModel(IDialogService dialogService)
    {
        this.dialogService = dialogService;
    }

    private async void ShowContentDialog()
    {
        var viewModel = new AddTextContentDialogViewModel();

        ContentDialogResult result = await dialogService.ShowContentDialogAsync<AddTextContentDialog>(viewModel)
        if (result == ContentDialogResult.Primary)
        {
            Texts.Add(dialogViewModel.Text);
        }
    }
}
```

### Showing a content dialog using implicit dialog type syntax
To show a content dialog using implicit dialog type syntax call `IDialogService.ShowContentDialogAsync` from the view model.

```c#
public class MainPageViewModel : INotifyPropertyChanged
{
    private readonly IDialogService dialogService;

    public MainPageViewModel(IDialogService dialogService)
    {
        this.dialogService = dialogService;
    }

    private async void ShowContentDialog()
    {
        var viewModel = new AddTextContentDialogViewModel();

        ContentDialogResult result = await dialogService.ShowContentDialogAsync(viewModel)
        if (result == ContentDialogResult.Primary)
        {
            Texts.Add(dialogViewModel.Text);
        }
    }
}
```