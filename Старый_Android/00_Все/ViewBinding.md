> что такое layoutInflater в binding = ActivityMainBinding.inflate(layoutInflater)   (именно с маленькой)

Плюсы:
Нулебезопасность
Скорость компиляции выше?
Не нужно делать глобальные / свойства класса что бы использовать переменные в нескольких местах 

1. Включить viewBinding в gradle
``` gradle
buildFeatures{  
    viewBinding = true  
}
```
2. Создайте объект Bunding для соответствующей Activity и работайте с ним
``` kotlin
class MainActivity : AppCompatActivity() {  
	// Создали переменную, инициализируем позже
    private lateinit var binding: ActivityMainBinding  
    override fun onCreate(savedInstanceState: Bundle?) {  
        super.onCreate(savedInstanceState)  
        // Присвоили 
        // Для каждой активити автоматически будет создаваться свой 
        // ActivityNameBinding
        binding = ActivityMainBinding.inflate(layoutInflater)  
        // Присвоить 
        setContentView(binding.root)  
		// Взаимодействие
        val view = binding.root  
        binding.idTVTest.setText("123")  
    }  
}
```