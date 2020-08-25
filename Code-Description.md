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
Here the layout activity_news is shown. A menu bar is shown in the left drawer with an array list of news, weather and traffic. here for the toolbar, title 'news' is given.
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


        mPager.setAdapter(mPagerAdapter);
       // mPagerAdapter.notifyDataSetChanged();
        mPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) {

            }

            @Override
            public void onPageSelected(int position) {
                Log.i("pageNo",String.valueOf(position));
            }
            @Override
            public void onPageScrollStateChanged(int state) {
            }
        });
        getNews();
    }
```
For sliding the pages we are calling the screenslidepagefragment. 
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

        @Override
        public int getCount() {

            return list.size();
        }
        @Override
        public int getItemPosition(Object object) {
            return POSITION_NONE;
        }
    }
```
The oncreate() method will call the getNews() function, which is used to fetch and display the news for user.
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
when the menu bar is clicked is checked by clicklistener function. If the position is 0 then it is news. If it is 1, then it will call the map activity. And if it is 2, it will go for weatherforecasting.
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
