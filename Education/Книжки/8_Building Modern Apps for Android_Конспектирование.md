# Глава 1: Принципы дизайна
## "Состояние" - это основа декларативных представлений
Компонент UI объединяет свое графическое представление (View) и его состояние.
Любое свойство или данные, которые изменяются в компоненте пользовательского интерфейса, могут быть представлены в виде состояния.

![[Declarative Views’s Hierarchy.png]]
Рисунок 1.1. Иерархия декларативных представлений
Экран мобильного приложения может содержать иерархию представлений, как показано на рисунке 1.1.
Каждое представление, в свою очередь, может содержать несколько переменных состояния. Например, все представления на рисунке 1.1 имеют состояние.
> Представления, которые содержат состояние или зависят от него, называются Stateful Views, а представления, которые не зависят от состояния, называются Stateless Views.

И Google, и Apple рекомендуют, насколько это возможно, создавать stateless view  состояния из-за следующих преимуществ использования этого типа.:
- Вы можете использовать их повторно.
- Они позволяют делегировать управление состоянием другим компонентам.
- Они функциональны и позволяют избежать побочных эффектов.

> Согласно этим рекомендациям, дизайн должен быть ориентирован на stateless view и преобразовывать Stateful Views в stateless view.

## Использование "State hoisting" для делегирования состояний
> Кратко: State hoisting - запихать состояния в родительский класс. Это позволяет использовать дочерние классы независимо от родительского и переиспользовать их.
State hoisting - это метод преобразования Stateful Views в stateless view. Это достигается путем инверсии управления, как показано в следующем фрагменте кода 1.2:


``` kotlin
// This is a Stateful View  
@Composable  
fun OrderScreen() {  
  
    var name by remember { mutableStateOf("") }  
    var phone by remember { mutableStateOf("") }  
  
    ContactInformation(  
        name = name,  
        onNameChange = { name = it },  
        phone = phone,  
        onPhoneChange = { phone = it })  
}  
  
// This is a Stateless View  
@Composable  
fun ContactInformation(  
    name: String,  
    onNameChange: (String) -> Unit,  
    phone: String,  
    onPhoneChange: (String) -> Unit  
) {  
    Column(  
        modifier = Modifier  
            .fillMaxSize()  
            .padding(8.dp),  
        horizontalAlignment = Alignment.CenterHorizontally  
    ) {  
        TextField(  
            label = {  
                Text("User name")  
            },  
            value = name,  
            onValueChange = onNameChange  
        )  
        Spacer(Modifier.padding(5.dp))  
        TextField(  
            label = {  
                Text("Phone number")  
            },  
            value = phone,  
            onValueChange = onPhoneChange  
        )  
        Spacer(Modifier.padding(5.dp))  
        Button(  
            onClick = {  
                println("Order generated for $name and phone $phone")  
            },  
        ) {  
            Text("Pay order")  
        }  
    }}
```
Во фрагменте кода 1.2 name и phone управление состоянием передано OrderScreen, поэтому ContactInformation не зависит от состояния данных и может быть повторно использована в других представлениях.
OrderScreen - stateful и ContactInformation - stateless

