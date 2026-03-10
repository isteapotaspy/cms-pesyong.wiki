### **CMS.Domain**
*   Entities
*   Enums
*   ValueObjects

### **CMS.Application**
*   Interfaces
*   Services
*   UseCases
*   DTOs
*   Validators
*   Common
*   ViewModels
     * ViewModelBase.cs         // _only if UI-agnostic_
     * PaginationViewModel.cs   // _only if UI-agnostic_
*   Commands
      * IAsyncCommand.cs
* State
     * CartState.cs
     * SessionState.cs


### **CMS.Infrastructure**
  * Persistence
  * Repositories
  * ExternalServices

### **CMS.Server**
  * Api
  * Endpoints
  * Controllers

### **CMS.WPF.Shared**
  * Converters
*   Behaviors
*   Controls
*   Themes
*   Navigation
*   Dialogs
*   ViewModels
    * WpfViewModelBase.cs        // _if this uses WPF-specific behavior_
    * ShellViewModelBase.cs      // _shared only if both apps use it_

### **CMS.WPF.Admin**
  * Views
*   ViewModels
*   Resources

### **CMS.WPF.Customer**
  * Views
*   ViewModels
*   Resources