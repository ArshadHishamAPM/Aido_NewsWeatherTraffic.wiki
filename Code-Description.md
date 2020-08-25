The main program when we click on the app will call the mainactivity. In main activity we will see the layout of activity_main.xml. On creating it will call the NewsActivity class. That is, it will move on to next activity news. On clicking the app, the user will first see the news details.
```
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Intent intent=new Intent(getApplicationContext(),NewsActivity.class);
        startActivity(intent);
    }
}
```
### NewsActivity
Here the layout activity_news is shown. A menu bar is shown in the left drawer with an array list of news, weather and traffic. here for the toolbar, title 'news' is given. It will call the ScreenSlidePageFragment() function. It will check the menu bar item clicked function for calling the corresponding activity.
```
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_news);

        progressBar = (ProgressBar)findViewById(R.id.progress) ;
        progressBar.setVisibility(View.VISIBLE);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        TextView mTitle = (TextView) toolbar.findViewById(R.id.toolbar_title);
        mTitle.setText("News");
        getSupportActionBar().setDisplayHomeAsUpEnabled(true);

        mDrawerLayout = (DrawerLayout) findViewById(R.id.drawer_layout);
        mDrawerList = (ListView) findViewById(R.id.left_drawer);
        ArrayList arrayList = new ArrayList();
        arrayList.add("News");
        arrayList.add("Traffic");
        arrayList.add("Weather");
        // Set the adapter for the list view
        mDrawerList.setAdapter(new ArrayAdapter<String>(this,
                R.layout.listtextview, arrayList));
        mDrawerToggle = new ActionBarDrawerToggle(this, mDrawerLayout,
                R.string.drawer_open, R.string.drawer_close) {

            /** Called when a drawer has settled in a completely closed state. */
            public void onDrawerClosed(View view) {
                super.onDrawerClosed(view);
                //getActionBar().setTitle("mTitle");
                invalidateOptionsMenu(); // creates call to onPrepareOptionsMenu()
            }

            /** Called when a drawer has settled in a completely open state. */
            public void onDrawerOpened(View drawerView) {
                super.onDrawerOpened(drawerView);
               // getActionBar().setTitle("mDrawerTitle");
                invalidateOptionsMenu(); // creates call to onPrepareOptionsMenu()
            }
        };

        // Set the drawer toggle as the DrawerListener
        mDrawerLayout.setDrawerListener(mDrawerToggle);

        // Set the list's click listener
        mDrawerList.setOnItemClickListener(new DrawerItemClickListener());

        mPager = (ViewPager) findViewById(R.id.pager);
        mPagerAdapter = new ScreenSlidePagerAdapter(getSupportFragmentManager(),list);
        
        getNews();
    }
```
For sliding the pages we are calling the screenslidepagefragment. So more news will be in the right side of the screen and we can slide each news. 
```
private class ScreenSlidePagerAdapter extends FragmentStatePagerAdapter {
        ArrayList<NewsModel> list1 = new ArrayList<>();
        public ScreenSlidePagerAdapter(android.support.v4.app.FragmentManager fm,ArrayList<NewsModel> list) {
            super(fm);
            list1 = list;
        }

        @Override
        public android.support.v4.app.Fragment getItem(int position) {
            Log.i("getItem",String.valueOf(position));
            progressBar.setVisibility(View.INVISIBLE);
            ScreenSlidePageFragment screenSlidePageFragment = new ScreenSlidePageFragment();
           // mPagerAdapter.notifyDataSetChanged();
            return   screenSlidePageFragment.newInstance(list1.get(position));
        }
    }
```
The oncreate() method will call the getNews() function, which is used to fetch and display the news for user. The result will be as JSON response which is further taken into our required format using model.
```
public void getNews(){
        //news Api org
        url = "https://newsapi.org/v1/articles?source=the-next-web&sortBy=latest&apiKey=0d913fbce03540799054a4633035a858";
        RequestQueue queue = Volley.newRequestQueue(this);
        JsonObjectRequest jsObjRequest = new JsonObjectRequest

                (Request.Method.GET, url, null, new Response.Listener<JSONObject>() {

                    @Override
                    public void onResponse(JSONObject response) {
                       Log.i("result",response.toString());
                        try {
                            String articles = response.get("articles").toString();
                            JSONArray array=new JSONArray(articles);
                            for(int i=0;i<array.length();i++){

                                JSONObject jsonpart = array.getJSONObject(i);
                                String title = jsonpart.get("title").toString();
                                String description = jsonpart.get("description").toString();
                                String urlToImage = jsonpart.get("urlToImage").toString();
                                String readmore = jsonpart.get("url").toString();

                                Log.i("title",title);
                                //jsonpart.get("description");
                                //jsonpart.get("urlToImage");
                                newsModel = new NewsModel();
                                newsModel.setTitle(title);
                                newsModel.setDescription(description);
                                newsModel.setReadmore(readmore);
                                newsModel.setUrlofImage(urlToImage);

                                list.add(newsModel);
                               // progress.dismiss();
                                mPagerAdapter.notifyDataSetChanged();
                            }
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }

                        Log.i("list",String.valueOf(list.size()));
                        Log.i("list",list.toString());

                    }
                }, new Response.ErrorListener() {

                    @Override
                    public void onErrorResponse(VolleyError error) {
                        // TODO Auto-generated method stub
                        Log.i("response",error.toString());

                    }
                });
        queue.add(jsObjRequest);
    }
```
It will call the newsModel() method. It is the class that gets the news from the google and it will pass the details of the news
 as a string back to the getNews() method, which will further display in the screen.
```
public class NewsModel {
    String title;
    String description;
    String urlofImage;
    public String getReadmore() {
        return readmore;
    }
    public void setReadmore(String readmore) {
        this.readmore = readmore;
    }
    String readmore;
    public String getDescription() {
        return description;
    }
    public void setDescription(String description) {
        this.description = description;
    }
    public String getTitle() {
        return title;
    }
    public void setTitle(String title) {
        this.title = title;
    }
    public String getUrlofImage() {
        return urlofImage;
    }
    public void setUrlofImage(String urlofImage) {
        this.urlofImage = urlofImage;
    }
}
```
The menu bar is clicked is checked by clicklistener function. If the position is 0, the drawer is closed. If it is 1, then it will call the maps activity and will move to its layout. And if it is 2, it will go for weather forecasting and its layout.
```
private class DrawerItemClickListener implements ListView.OnItemClickListener {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
            if(position==0){
                mDrawerLayout.closeDrawers();
                return;
            }
            if(position==1){
                        Intent intent = new Intent(getApplicationContext(),MapsActivity.class);
                        startActivity(intent);
                        finish();
            }
            if(position==2){
                        Intent intent = new Intent(getApplicationContext(),WeatherForcast.class);
                        startActivity(intent);
                        finish();
            }
        }
    }
```
### MapsActivity
if the position of the item clicked on the menu bar is 1, the news activity will call the map activity. While calling this activity, the oncreate() method will display the layout activity_maps with the toolbar title as Traffic. 
```
        setContentView(R.layout.activity_maps);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        TextView mTitle = (TextView) toolbar.findViewById(R.id.toolbar_title);
        mTitle.setText("Traffic");
```
This activity will check whether any designation address is given by the user to check the traffic. If no address is given, it will give the message as 'please enter the address'. It will a;so call the drawer layout as same as newsactivity.
```
        address = (EditText) findViewById(R.id.address);
        address.setOnEditorActionListener(new TextView.OnEditorActionListener() {
            public boolean onEditorAction(TextView v, int actionId, KeyEvent event) {
                if ((event != null && (event.getKeyCode() == KeyEvent.KEYCODE_ENTER)) || (actionId == EditorInfo.IME_ACTION_DONE)) {
                    Log.i("pressed","Enter pressed");
                    inputManager.hideSoftInputFromWindow(
                            getCurrentFocus().getWindowToken(),
                            InputMethodManager.HIDE_NOT_ALWAYS);
                    String name = address.getText().toString();
                    if(name!=null){
                        String name1 = name.replaceAll(" ","+");
                        getRoute(name1);
                    }
                    else {

                        Toast.makeText(getApplicationContext(),"Please Enter destination",Toast.LENGTH_SHORT).show();
                    }
                }
                return true;
            }
        });
```
It will call the getRoute() function if the entered address string is not null. Passing the address as string to the url and feteching the data as response. It will get the altitude and longitude. If the location is changed, it will get the current poosition.
```
  public void getRoute(String addressName) {
        url = "https://maps.googleapis.com/maps/api/geocode/json?address="+addressName+"&key=AIzaSyBu4xO13m6GZCiUWmsZcYo2thfZF390zfo";
        RequestQueue queue = Volley.newRequestQueue(this);
        JsonObjectRequest jsObjRequest = new JsonObjectRequest
                (Request.Method.GET, url, null, new Response.Listener<JSONObject>() {

                    @Override
                    public void onResponse(JSONObject response) {
                       if(destinatiomarker!=null){
                           destinatiomarker.remove();
                       }
                        Log.i("response", response.toString());
                        String location = null;
                        try {
                            location = response.getString("results").toString();
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                        try {
                            JSONArray array = new JSONArray(location);

                            for(int i=0;i<array.length();i++){
                            JSONObject part = array.getJSONObject(i);
                                String geometry = part.getString("geometry");
                                Log.i("geometry",geometry);

                                JSONObject part1=new JSONObject(geometry);
                                JSONObject part2=part1.getJSONObject("location");


                             lat1 = part2.getDouble("lat");
                             lng1 = part2.getDouble("lng");
                                destination = new LatLng(lat1,lng1);
                            Log.i("lat1andLng1",String.valueOf(lat1)+"  "+String.valueOf(lng1));
                                //LatLng latLng = new LatLng(lat1, lng1);
                                MarkerOptions markerOptions = new MarkerOptions();

                                markerOptions.position(destination);
                                markerOptions.title("destination");
                                markerOptions.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_RED));
                                destinatiomarker = mMap.addMarker(markerOptions);
                                //move map camera
                                mMap.moveCamera(CameraUpdateFactory.newLatLng(destination));
                                //mMap.animateCamera(CameraUpdateFactory.zoomTo(20));
                                if(MarkerPoints.size()>0){
                                MarkerPoints.add(1,destination);
                                }
                           }
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }

                        drawpath();
                    }
                }, new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                    }
                });
        queue.add(jsObjRequest);

    }
```
If the user clicks on the menu bar items and if the position is 0, it will call the news activity and display its layout. If the position is 1, it will remain in the same traffic page and will close the drawer. If the position is 2,it will call the weather forecast activity and shows its layout page.
```
   private class DrawerItemClickListener implements ListView.OnItemClickListener {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
            if(position==0){
                Intent intent = new Intent(getApplicationContext(),NewsActivity.class);
                startActivity(intent);
                finish();
            }
            if(position==1){
                mDrawerLayout.closeDrawers();
                return;
            }
            if(position==2){
                Intent intent = new Intent(getApplicationContext(),WeatherForcast.class);
                startActivity(intent);
                finish();
            }
        }
    }
```
### Weather
When the user clicks on menu bar,weather, the position is 2 and main program will call the weatherforecast class. It will display the layout content_weather_forcast and set title as weather. First it will show the weather report of Palo Alto. The user can enter the city name where in which we want the weather report. If the user had entered any city name or removed Palo Alto it will call the function getWeather().
```
        setContentView(R.layout.content_weather_forcast);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        TextView mTitle = (TextView) toolbar.findViewById(R.id.toolbar_title);
        mTitle.setText("Weather");
        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        cityname = (EditText) findViewById(R.id.cityName);
        cityname.setText("Palo Alto");
        mRecyclerView = (RecyclerView) findViewById(R.id.recycler_view);
        mRecyclerView.setHasFixedSize(true);
        cityname.setOnEditorActionListener(new TextView.OnEditorActionListener() {
            public boolean onEditorAction(TextView v, int actionId, KeyEvent event) {
                if ((event != null && (event.getKeyCode() == KeyEvent.KEYCODE_ENTER)) || (actionId == EditorInfo.IME_ACTION_DONE)) {
                    Log.i("pressed","Enter pressed");
                    inputManager.hideSoftInputFromWindow(
                            getCurrentFocus().getWindowToken(),
                            InputMethodManager.HIDE_NOT_ALWAYS);
                    String name = cityname.getText().toString();
                    if (name != null) {
                        url = "http://api.openweathermap.org/data/2.5/forecast?q="+name+"&appid=291b3a14d9367e0fff371be2a1912b44";
                        getWeather(url);
                    }
                    else {

                        Toast.makeText(getApplicationContext(),"Please Enter city name",Toast.LENGTH_SHORT).show();
                    }
                }
                return true;
            }
        });
```
The getWeather() is given below. It will get the weather report as JSON response and will pass it to weatherModel() function. From there it will display in the correct model. 
```
public void getWeather(String url){
        RequestQueue queue = Volley.newRequestQueue(this);
        JsonObjectRequest jsObjRequest = new JsonObjectRequest
                (Request.Method.GET, url, null, new Response.Listener<JSONObject>() {

                    @Override
                    public void onResponse(JSONObject response) {
                        wheatherDataList.clear();
                        String message="",main=null,description=null;
                        Log.i("response","called");
                        Log.i("response", response.toString());
                        String weatherinfo= null;
                        try {
                            weatherinfo = response.getString("list");
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                        Log.i("weatherinfo",weatherinfo);
                        JSONArray array= null;
                        try {
                            array = new JSONArray(weatherinfo);
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                        for(int i=0;i<array.length();i++) {
                            JSONObject jsonPart = null;
                            try {
                                jsonPart = array.getJSONObject(i);
                                Log.i("date", jsonPart.getString("dt_txt"));
                                String date = jsonPart.getString("dt_txt");
                                String object = jsonPart.getString("main");
                                JSONObject object1 = new JSONObject(object);
                                Log.i("temp", object1.getString("temp"));
                                String temp = object1.getString("temp");
                                String humidity = object1.getString("humidity");
                                String pressure = object1.getString("pressure");
                                Log.i("humidity", object1.getString("humidity"));
                                Log.i("pressure", object1.getString("pressure"));

                                String weather = jsonPart.getString("weather");
                                JSONArray array1 = new JSONArray(weather);
                                for (int j = 0; j < array1.length(); j++) {
                                    JSONObject jsonPart1 = array1.getJSONObject(j);
                                    weatherModel = new WeatherModel();
                                    main = jsonPart1.getString("main");
                                    Log.i("main", jsonPart1.getString("main"));
                                    description = jsonPart1.getString("description");
                                    Log.i("description", jsonPart1.getString("description"));
                                    message += main + ":" + description + "\r\n";
                                    String listcontent = main + ":" + description;
                                    list.add(listcontent);
                                    weatherModel.setWeatherinfo(description);
                                    weatherModel.setDate(date);
                                    Log.i("date1", weatherModel.getDate());
                                    weatherModel.setHumidity(humidity);
                                    weatherModel.setPressure(pressure);
                                    weatherModel.setTemp(temp);
                                    wheatherDataList.add(weatherModel);
                                }
                                mRecyclerView.setAdapter(new RecylerviewAdapter(WeatherForcast.this,wheatherDataList));
                            } catch (JSONException e) {
                                e.printStackTrace();
                            }
                        }
                    }
                }, new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                        // TODO Auto-generated method stub
                        Log.i("response",error.toString());
                    }
                });
        queue.add(jsObjRequest);
    }
```
Here, we are fetching the data date wise. It will display the data based on the latest date and time. It will fetch the JSON response and will change it into the string model which we want to display. 
```
public WeatherModel() {
    }

    public void setWeatherinfo(String weatherinfo) {
        this.weatherinfo = weatherinfo;
    }

    public String getTemp() {
        return temp;
    }

    public void setTemp(String temp) {
        this.temp = temp;
    }

    public String getHumidity() {
        return humidity;
    }

    public void setHumidity(String humidity) {
        this.humidity = humidity;
    }

    public String getPressure() {
        return pressure;
    }

    public void setPressure(String pressure) {
        this.pressure = pressure;
    }

    public String getDate() {
        return date;
    }

    public void setDate(String date) {
        this.date = date;
    }

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(weatherinfo);
        dest.writeString(temp);
        dest.writeString(humidity);
        dest.writeString(date);
        dest.writeString(pressure);
```
It will also check the item clicked in the menu bar. If the item clicked is new, which have position 0, it will call the news activity. If the position of item clicked is 1, that is traffic will execute the maps activity. If the item clicked is weather itself, the drawer will be closed.
```
private class DrawerItemClickListener implements ListView.OnItemClickListener {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
            if(position==0){
                Intent intent = new Intent(getApplicationContext(),NewsActivity.class);
                startActivity(intent);
                finish();
            }
            if(position==1){
                Intent intent = new Intent(getApplicationContext(),MapsActivity.class);
                startActivity(intent);
                finish();
            }
            if(position==2){
                mDrawerLayout.closeDrawers();
            return;
            }
        }
    }
```
