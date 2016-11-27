Content dialogs in UWP that don't inherit from `ContentDialog` are called _custom content dialogs_. These custom content dialogs are supported, but in order for `DialogService` to know how to interact with them, you will have to implement a specific interface.

### The `IContentDialog` interface

The properties and methods of the interface is a subset of the `ContentDialog` API, and those familiar with UWP should be familiar with their purpose.

```csharp
/// <summary>
/// Interface describing a content dialog.
/// </summary>
/// <remarks>
/// This interface is intended for use when custom content dialogs, i.e. dialogs not inheriting
/// from <see cref="ContentDialog"/>, should be shown.
/// </remarks>
public interface IContentDialog
{
    /// <summary>
    /// Gets or sets the data context for a <see cref="FrameworkElement"/> when it participates
    /// in data binding.
    /// </summary>
    object DataContext { get; set; }

    /// <summary>
    /// Begins an asynchronous operation to show the dialog.
    /// </summary>
    /// <returns>
    /// An asynchronous operation showing the dialog. When complete, returns a
    /// <see cref="ContentDialogResult"/>.
    /// </returns>
    IAsyncOperation<ContentDialogResult> ShowAsync();
}
```

### Showing a custom content dialog using explicit dialog type syntax

The difference between showing a content dialog inheriting from `ContentDialog` or a custom content dialog inheriting from `IContentDialog` is that the latter requires you to call `IDialogService.ShowCustomContentDialogAsync<T>` instead of `IDialogService.ShowContentDialogAsync<T>`.

### Showing a custom content dialog using implicit dialog type syntax

The code required for showing a content dialog is exactly the same indifferent of whether the content dialog is inheriting from `ContentDialog` or `IContentDialog`.
