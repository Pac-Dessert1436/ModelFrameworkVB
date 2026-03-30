# `ModelFrameworkVB` - Enterprise-Ready Model Framework for VB.NET

## Description

`ModelFrameworkVB` is a comprehensive VB.NET framework for building robust, maintainable applications with reactive state management, dependency injection, transaction support, and async operation management. It is heavily inspired by the [easy-model](https://github.com/ZYF93/easy-model) library which was originally developed by Zhang Yifan ([@ZYF93](https://github.com/ZYF93)) for TypeScript and the React framework.

This VB.NET library is an enterprise-grade framework designed to simplify complex application development in VB.NET. It provides a cohesive set of patterns and utilities for managing application state, handling transactions, implementing dependency injection, and working with asynchronous operations. Using this framework, developers can easily build better VB.NET applications with one pattern at a time.

## Features

### 1. **Transaction Management** ⚡
- **Atomic Transactions**: Execute multiple operations atomically - all succeed or all fail
- **Rollback Support**: Automatic rollback on failures with exception handling
- **Thread-Safe**: Singleton pattern with thread-safe transaction execution
- **Logging Integration**: Built-in support for transaction logging and monitoring

### 2. **Observable Pattern** 🔍
- **Observable(Of T)**: Reactive wrapper for any object with property change notifications
- **Property Watching**: Subscribe to property changes with granular control
- **INotifyPropertyChanged**: Seamless integration with .NET data binding
- **Nested Object Support**: Automatic handling of nested observable objects

### 3. **Dependency Injection** 🏗️
- **IoCContainer**: Full-featured dependency injection container with namespace isolation
- **Constructor & Value Registration**: Register types with constructors or singleton values
- **Attribute-Based Injection**: Use `[Inject]` attribute for automatic property injection
- **Namespace Support**: Isolate dependencies by context with namespace containers

### 4. **Provider Pattern** 📦
- **Singleton Management**: Automatic instance management with weak references
- **Finalization Callbacks**: Register cleanup actions for instance disposal
- **Key-Based Resolution**: Retrieve instances by specific keys for contextual usage
- **Thread-Safe Operations**: Concurrent-safe instance management

### 5. **Async Operation Management** ⏱️
- **Loading State Tracking**: Prevent duplicate concurrent async operations
- **Result Caching**: Cache expensive operations with `Once` decorator
- **Global Loading State**: Track overall application loading status
- **Method-Level Control**: Fine-grained control over individual async methods

### 6. **Utility Functions** 🛠️
- **Resolver Bundles**: Simplify async/await patterns with promise-like structures
- **Type-Safe Operations**: Generic utilities for common async patterns

## Quick Start

### Installation

1. Clone or download the repository:
   ```bash
   git clone https://github.com/Pac-Dessert1436/ModelFrameworkVB.git
   cd ModelFrameworkVB
   ```
2. Add the project reference of `ModelFrameworkVB` to your project:
   ```vb
   dotnet add path/to/YourProject.vbproj reference ModelFrameworkVB.vbproj
   ```

### Basic Usage

#### Transaction Management
```vb
' Define a transaction
Public Class MoneyTransferTransaction
    Implements ITransaction(Of BankAccount)
    
    Public Property SavedState As BankAccount Implements ITransaction(Of BankAccount).SavedState
    
    Public Sub New(account As BankAccount, amount As Decimal)
        SavedState = account.Clone()
        _amount = amount
    End Sub
    
    Public Sub Commit() Implements ITransaction(Of BankAccount).Commit
        If SavedState.Balance < _amount Then
            Throw New InvalidOperationException("Insufficient funds")
        End If
        SavedState.Balance -= _amount
    End Sub
    
    Public Sub Rollback(ex As Exception) Implements ITransaction(Of BankAccount).Rollback
        SavedState.Balance = SavedState.Balance ' Restore original state
    End Sub
End Class

' Execute transactions atomically
Dim transactionModel = TransactionModel(Of BankAccount).Instance

transactionModel.AddTransaction(New MoneyTransferTransaction(account1, 100))
transactionModel.AddTransaction(New MoneyTransferTransaction(account2, -100))

transactionModel.ExecuteTransactions(rethrow:=True, 
    logAction:=Sub(msg) Console.WriteLine(msg))
```

#### Observable Pattern
```vb
Dim customer = New Customer With {.Name = "John", .Age = 30}
Dim observable = customer.Observe()

' Watch for property changes
Dim unwatch = observable.Watch("Name", 
    Sub(propName, oldVal, newVal)
        Console.WriteLine($"{propName} changed from {oldVal} to {newVal}")
    End Sub)

customer.Name = "Jane" ' Triggers watcher
```

#### Dependency Injection
```vb
' Setup container
Dim container = IoCContainer.GetContainer("App")
container.RegisterConstructor(Of UserService)()
container.RegisterValue(Of String)("DatabaseConnectionString")

' Resolve dependencies
Dim userService = container.Resolve(Of UserService)()
Dim connectionString = container.Resolve(Of String)()

' Attribute-based injection
Public Class UserController
    <Inject("App")>
    Public Property Service As UserService
End Class
```

#### Async Operation Management
```vb
Dim loader = Loader.CurrentLoader

' Prevent duplicate calls
Dim loadUser = loader.Load(Async Function()
    Return Await httpClient.GetAsync("/api/users/123")
End Function)

' Execute only once
Dim loadConfig = loader.Once(Async Function()
    Return Await LoadConfigurationAsync()
End Function)

' Check loading state
If loader.IsLoading("LoadUserData") Then
    ShowLoadingIndicator()
End If
```

## Architecture

### Core Components

#### TransactionModel(Of T)
- **Purpose**: Atomic transaction execution with rollback support
- **Key Features**: Thread-safe singleton, exception handling, logging integration
- **Use Cases**: Financial operations, data consistency, multi-step processes

#### Observable(Of T)
- **Purpose**: Reactive state management with property change notifications
- **Key Features**: INotifyPropertyChanged implementation, watcher system
- **Use Cases**: MVVM patterns, UI data binding, real-time updates

#### IoCContainer
- **Purpose**: Dependency injection with namespace isolation
- **Key Features**: Constructor/value registration, attribute-based injection
- **Use Cases**: Service layer, plugin architecture, testing

#### Provider(Of T)
- **Purpose**: Singleton instance management with lifecycle control
- **Key Features**: Weak references, finalization callbacks, key-based resolution
- **Use Cases**: Service instances, cached objects, resource management

#### Loader
- **Purpose**: Async operation management and state tracking
- **Key Features**: Duplicate prevention, result caching, global state tracking
- **Use Cases**: API calls, database operations, file loading

## Advanced Usage

### Transaction Patterns

#### Complex Business Transactions
```vb
Public Class OrderProcessingTransaction
    Implements ITransaction(Of OrderContext)

    Public Property SavedState As OrderContext Implements ITransaction(Of OrderContext).SavedState

    Public Sub New()
        SavedState = New OrderContext
    End Sub
    
    Public Sub New(order As OrderContext)
        SavedState = order.MemberwiseClone()
    End Sub
    
    Public Sub Commit() Implements ITransaction(Of OrderContext).Commit
        ' 1. Validate inventory
        If Not ValidateInventory() Then Throw New Exception("Out of stock")
        ' 2. Process payment
        If Not ProcessPayment() Then Throw New Exception("Payment failed")
        ' 3. Update inventory
        UpdateInventory()
        ' 4. Send confirmation
        SendConfirmationEmail()
    End Sub
    
    Public Sub Rollback(ex As Exception) Implements ITransaction(Of OrderContext).Rollback
        ' Rollback all changes in reverse order
        CancelConfirmationEmail()
        RestoreInventory()
        RefundPayment()
    End Sub
End Class
```

### Reactive Programming

#### Complex Property Dependencies
```vb
Dim person = New Person With {.FirstName = "John", .LastName = "Doe"}
Dim observable = person.Observe()

' Watch multiple properties
observable.Watch("FirstName", AddressOf OnNameChanged)
observable.Watch("LastName", AddressOf OnNameChanged)

Private Sub OnNameChanged(propName As String, oldVal As Object, newVal As Object)
    person.FullName = $"{person.FirstName} {person.LastName}"
End Sub
```

### Advanced IoC Scenarios

#### Namespace Isolation
```vb
' Separate containers for different modules
Dim webContainer = IoCContainer.GetContainer("Web")
Dim apiContainer = IoCContainer.GetContainer("API")

webContainer.RegisterValue(Of String)("WebConfig")
apiContainer.RegisterValue(Of String)("ApiConfig")

' Resolve from specific context
Dim webConfig = webContainer.Resolve(Of String)()
Dim apiConfig = apiContainer.Resolve(Of String)()
```

## Best Practices

### Transaction Management
1. **Keep Transactions Small**: Break complex operations into smaller transactions
2. **Handle Exceptions Properly**: Always implement comprehensive rollback logic
3. **Use Descriptive Logging**: Log transaction steps for debugging and auditing
4. **Test Rollback Scenarios**: Ensure rollback works correctly in failure cases

### Dependency Injection
1. **Use Namespaces**: Isolate dependencies by feature or module
2. **Register Interfaces**: Prefer interface registration over concrete types
3. **Avoid Service Locator**: Use constructor injection when possible
4. **Manage Lifecycles**: Understand when to use singletons vs. transient instances

### Async Operations
1. **Use Loading States**: Provide user feedback during async operations
2. **Cache Appropriately**: Use `Once` for expensive, idempotent operations
3. **Handle Errors**: Implement proper error handling for async methods
4. **Monitor Performance**: Track async operation performance and bottlenecks

## Performance Considerations

- **Observable Overhead**: Property watching adds minimal overhead
- **Transaction Memory**: Each transaction stores state - manage transaction size
- **IoC Performance**: Container resolution is optimized for performance
- **Async Efficiency**: Loading management prevents redundant operations

## Testing

The framework is designed with testability in mind:
- **Mockable Dependencies**: IoC container supports easy mocking
- **Isolated Transactions**: Each transaction can be tested independently
- **Predictable State**: Observable pattern ensures consistent state management

## License

This project is licensed under the BSD-3-Clause License. Please refer to the [LICENSE](LICENSE) file for details.

## Support

For issues, questions, or feature requests, please open an issue on our GitHub repository.