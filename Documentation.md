# Welcome to documentation about Nerv library

## ReactiveProperty

*ReactiveProperty aims to simplify work with XAML properties.*

### Concept

ReactiveProperty single class for manage reactive property.  
Usually you code look at (it pseudocode) this:
```csharp
public Property {
   get {
      return m_Value;
   }
   set {
      SetAndRaiseProperty(m_Value, value);
   }
}
```
Issue there what get method is symmetric, means that if user input or our code call get it will be same, but set method not.  
User input call Set method after changes in UI (and in common case don't need to raise property) but our code call Set method before it and require raise property for UI that it also figure out changes have a place.  
What because ReactiveProperty has two different behavior for two that cases:
1. From application code (usually ViewModel). It means we change the value as Prop.SetValue(newValue). It executing in our code.
2. From user input (or from Xaml Framework). It means user input change the value as Prop.Value = newValue. In the common case, this executing not in our code.  

Simple example for reactive property:
```csharp
// definition
public ReactiveProperty<int> Property { get; private set; }

//in constructor
void Constructor() {
   //....

   // We create ReactiveProperty with default behavior for raise property (more info below)
   Property = new ReactiveProperty<int>( 1 ); // the first parameter is required and contains the initial value for the property, in our case it will be 1.

   //...
}

//in command or another code where need change value for property
void changeValue() {
   Property.SetValue(5); // new value will be 5 and for default behaviour property will be raised
}

```
It same as code above in pseudocode but you don't need write get/set section of property.  
But what about change standard behavior?  
```csharp
Property = new ReactiveProperty<int>( 1 , raiseCallback: false );

// I set raiseCallback to false

Property.SetValue(5); // but after this line code property not be raised and UI don't change too.
//...
// maybe you need change value few times
Property.SetValue(10);
Property.SetValue(20);
//....
Property.RaiseProperty(); // to let UI know about the changes need add this line

```
In this example we separate set value and raise property to two lines.  
You need manually call method RaiseProperty for raise property.

## ReactiveContext

## Commands
