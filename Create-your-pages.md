1. Create a new class
2. If need to be visible in the menu, add this class decorator: 
```
[AddToMenu(Title = "My Page", Route = route)]
```
3. Add a route to your page with the default Route class decorator:
```
[Route(route)]
```
4. Which basic action need the user able to do? (Insert, Modify, Delete)
```
[BasicActions(true, true, true)]
```
5. Which type of page need to be? 
This is choose from the derived class:
```
public class A: ListPage<T>
public class B: CardPage<T>
public class C: WorksheetPage<T, TList>
```
**`T` need to be the source of your data**
6. In the `OnInitialized()` add the visible fields: 
```
 VisibleFields = new List<VisibleField<TestListPage>>()        {
      new VisibleField<TestListPage>(nameof(Test)){ Getter = f => f.Test, Setter = (f, v) =>  f.Test = v as string},
};
```
7. Add a title to your page by overriding the property `Title`
8. Do you want to create a page Action? Create a public void method and add this decorator:
```
[PageAction("Restore")]
```


If you want to see whats Blazorgen is capable of, take a look to the TestNet6 Project
