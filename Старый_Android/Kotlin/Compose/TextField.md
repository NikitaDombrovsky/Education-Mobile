```` kotlin
val inputvalue = remember { mutableStateOf(TextFieldValue()) }  
TextField(  
value = task.text,  
// onValueChange = { inputvalue.value = it },  
onValueChange = { },  
placeholder = { Text(text = "Text") },  
modifier = Modifier  
.fillMaxSize()  
.background(color = Color(task.color)),  
colors = TextFieldDefaults.colors(  
focusedContainerColor = colorScheme.primary,  
unfocusedContainerColor = Color(task.color),  
  
),  
keyboardOptions = KeyboardOptions(  
// below line is use for capitalization  
// inside our text field.  
capitalization = KeyboardCapitalization.None,  
  
// below line is to enable auto  
// correct in our keyboard.  
autoCorrect = true,  
  
// below line is used to specify our  
// type of keyboard such as text, number, phone.  
keyboardType = KeyboardType.Text,  
),  
// below line is use to specify  
// styling for our text field value.  
textStyle = TextStyle(color = Color.Black,  
// below line is used to add font  
// size for our text field  
//fontSize = TextUnit.Companion.Sp(value = 15),  
fontSize = TextUnit.Companion.Unspecified,  
  
// below line is use to change font family.  
fontFamily = FontFamily.SansSerif  
),  
// maxLines = 2,  
/* leadingIcon = {  
// In this method we are specifying  
// our leading icon and its color.  
Icon(imageVector = Icons.Filled.AccountCircle, contentDescription = "", tint = colorResource(id = R.color.purple_200))  
},*/  
// trailing icons is use to add  
// icon to the end of text field.  
/* trailingIcon = {  
//Icon(Icons.Filled.Info, tint = colorResource(id = R.color.purple_200))  
Icon(imageVector = Icons.Filled.Info, contentDescription = "", tint = colorResource(id = R.color.purple_200))  
}*/  
  
)

````