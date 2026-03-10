**App.Domain**
  Entities
  Enums
  ValueObjects

**App.Application**
  Interfaces
  Services
  UseCases
  DTOs
  Validators
  Common
    ViewModels
      ViewModelBase.cs         // only if UI-agnostic
      PaginationViewModel.cs   // only if UI-agnostic
    Commands
      IAsyncCommand.cs
    State
      CartState.cs
      SessionState.cs

**App.Infrastructure**
  Persistence
  Repositories
  ExternalServices

**App.Server**
  Api
  Endpoints
  Controllers

**App.WPF.Shared**
  Converters
  Behaviors
  Controls
  Themes
  Navigation
  Dialogs
  ViewModels
    WpfViewModelBase.cs        // if this uses WPF-specific behavior
    ShellViewModelBase.cs      // shared only if both apps use it

**App.WPF.Admin**
  Views
  ViewModels
  Resources

**App.WPF.Customer**
  Views
  ViewModels
  Resources