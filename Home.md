### QtPropertyObserver<br/>

The QtPropertyObserver Library can make the properties setter auto complete PropertyChanged(from interface INotifyPropertyChanged).<br/>

You can use [nuget](https://www.nuget.org/packages/QtPropertyObserver/) to install the library <br/>

For example:<br/>

`public class MainViewModel : INotifyPropertyChanged`<br/>
`{`<br/>
 &emsp;&emsp;`public event PropertyChangedEventHandler PropertyChanged;`<br/><br/>
 &emsp;&emsp;`private string m_Value = null;`<br/>
 &emsp;&emsp;`public string Value`<br/>
 &emsp;&emsp;`{`<br/>
 &emsp;&emsp;&emsp;&emsp;`get => m_Value;`<br/>
 &emsp;&emsp;&emsp;&emsp;`set { m_Value = value; PropertyChanged(this, new PropertyChangedEventArgs(nameof(Value)));}`<br/>
 &emsp;&emsp;`}`<br/>
<br/>`}`<br/>

Now you can use the library like this:<br/>

`public class MainViewModel : INotifyPropertyChanged`<br/>
`{`<br/>
 &emsp;&emsp;`public event PropertyChangedEventHandler PropertyChanged;`<br/><br/>
 &emsp;&emsp;`private static QtPropertyObserver<MainWindowViewModel> m_PropertyObserver =`<br/>
 &emsp;&emsp; `new QtPropertyObserver<MainWindowViewModel>();`<br/><br/>
 &emsp;&emsp;`public string Value { get; set; }`<br/>
<br/>`}`<br/>

PS:
1. QtPropertyObserver<T> must be a static Field