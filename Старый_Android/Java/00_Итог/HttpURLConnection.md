``` java
public class MainActivity extends AppCompatActivity {  
  
    @Override  
    protected void onCreate(Bundle savedInstanceState) {  
        super.onCreate(savedInstanceState);  
        EdgeToEdge.enable(this);  
        setContentView(R.layout.activity_main);  
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {  
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());  
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);  
            return insets;  
        });  
        try {  
            //  URL url = new URL("http://127.0.0.1:8000/api/catalog/");  
            //URL urlCategory = new URL("http://10.0.2.2:8000/api/catalog/");           // URL urlCategoryId = new URL("http://10.0.2.2:8000/api/catalog/?category=1");           // URL urlAuth = new URL("http://10.0.2.2:8000/api/signup/");            URL urlCategoty = new URL("http://10.0.2.2:8000/api/profiles/");  
            GetCategoryTask getCategoryTask = new GetCategoryTask();  
            getCategoryTask.execute(urlCategoty);  
        } catch (Exception e) {  
            throw new RuntimeException(e);  
        }  
    }  
  
    private class GetCategoryTask extends AsyncTask<URL, Void, JSONObject> {  
  
        @Override  
        protected JSONObject doInBackground(URL... urls) {  
            HttpURLConnection connection = null;  
  
            try {  
                connection = (HttpURLConnection) urls[0].openConnection();  
  
/*                // TODO Для авторизации  
                String userCredentials = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxODAzMTIwNzQxLCJpYXQiOjE3MTY3MjA3NDEsImp0aSI6IjE4NTg5OTdlZjI3NDQ4MWZhZjI5OTc0YjcxNmJkZDA0IiwidXNlcl9pZCI6M30.6wQGu4lg4X3pzfMgKwZGWOcdcSYqvPJrU5MV-agDoH8";                String basicAuth = "Bearer " + userCredentials;                connection.setRequestProperty ("Authorization", basicAuth);*/  
/*                //TODO Для поста  
            String parammetrs = "email=email1@email.com&password=1234567890";                connection.setRequestMethod("POST");                connection.setDoOutput(true);                connection.setDoInput(true);                // Необязательно                //connection.setRequestProperty("Content-Length", "" + Integer.toString(parammetrs.getBytes().length));                OutputStream os = connection.getOutputStream();                os.write(parammetrs.getBytes("UTF-8"));*/  
                int response = connection.getResponseCode();  
                if (response == HttpURLConnection.HTTP_OK) {  
                    StringBuilder builder = new StringBuilder();  
                    try (BufferedReader reader = new BufferedReader(  
                            new InputStreamReader(connection.getInputStream())  
                    )) {  
                        String line;  
                        while ((line = reader.readLine()) != null) {  
                            builder.append(line);  
                        }  
                    }  
                    return new JSONObject(builder.toString());  
                }  
            } catch (Exception e) {  
                throw new RuntimeException(e);  
            } finally {  
                connection.disconnect();  
            }  
            return null;  
        }  
  
        @Override  
        protected void onPostExecute(JSONObject jsonObject) {  
            convertToJsonCategory(jsonObject);  
            super.onPostExecute(jsonObject);  
        }  
    }  
    private void convertToJsonCategory(JSONObject object){  
        try {  
            JSONArray list = object.getJSONArray("results");  
            Log.e("!", list.toString());  
            for (int i = 0; i < list.length(); ++i){  
                JSONObject res = list.getJSONObject(i);  
                String name = res.getString("name");  
                Log.e(""+i, name);  
            }  
  
        } catch (JSONException e) {  
            throw new RuntimeException(e);  
        }  
    }  
}
```