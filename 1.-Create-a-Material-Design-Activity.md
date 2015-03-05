# Activity
Extend your activity by one of mine:  
### 1. Basic Activity  
*Your Activity will be a basic Activity with Material Design.*
#### Functionalities  
* Material Design with API >= 9  

#### Code  
```java
// /!\ Import my Activity class (not android.app.Activity). /!\
import com.blunderer.materialdesignlibrary.activities.Activity;

public class MyActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // /!\ Do not call setContentView() but use getContentView() below. /!\
        
        // TODO: write your code here
    }

    @Override
    protected int getContentView() {
        return R.layout.activity_main;
    }

}
```

### 2. ListViewActivity
*Your Activity will contain a ListView (with or not the Material Design Pull To Refresh).*  
#### Functionalities  
* Material Design with API >= 9  
* Pull To Refresh implemented
* No need layout (except if you want a custom layout)  

#### Code
```java
import com.blunderer.materialdesignlibrary.activities.ListViewActivity;

public class MyListViewActivity extends ListViewActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // /!\ Do not call setContentView() but use getContentView() below. /!\
        
        // TODO: write your code here
    }

    @Override
    protected ListAdapter getListAdapter() {
        return new ArrayAdapter<>(
                this,
                R.layout.activity_listview_row,
                new ArrayList<>(Arrays.asList(
                        getString(R.string.item1),
                        getString(R.string.item2),
                        getString(R.string.item3)
                ))
        );
    }

    @Override
    protected boolean useCustomContentView() {
        // If return true, the layout activity will be your own layout
        // specified by getCustomContentView() below.
        return true;
    }

    @Override
    protected int getCustomContentView() {
        // /!\ Only called if useCustomContentView() is true. /!\

        // Return a layout resource, 0 otherwise.
        return R.layout.activity_listview_custom;
    }

    @Override
    protected boolean pullToRefreshList() {
        // If return true, your activity will contain a Pull To Refresh (SwipeRefreshLayout).
        return true;
    }

    @Override
    protected int[] getPullToRefreshColorResources() {
        // Return a color resource array for the Pull To Refresh.
        return new int[]{R.color.color_primary};
    }

    @Override
    protected void onRefresh() {
        // Called when the user is refreshing the ListView.

        // TODO: write your refreshing code here: e.g. call a server to get data.

        // TODO: write your updating code here: updating the ListView.

        // /!\ When you have updated the ListView with the new data,
        // hide the Pull To Refresh by calling setRefreshing(false). /!\
        setRefreshing(false);
    }

    @Override
    protected void onItemClick(AdapterView<?> adapterView, View view, int position, long l) {
        // Called when the user has clicked on a ListView item.

        // TODO: write your code here.
    }

    @Override
    protected boolean onItemLongClick(AdapterView<?> adapterView, View view, int position, long l) {
        // Called when the user has long clicked on a ListView item.

        // TODO: write your code here.
        return true;
    }

}
```

### 3. NavigationDrawerActivity
*Your Activity will contain a NavigationDrawer.*  
#### Functionalities  
* Material Design with API >= 9  
* Easily to add Items
* No need layout  

#### Code
```java
import com.blunderer.materialdesignlibrary.activities.NavigationDrawerActivity;

public class MyNavigationDrawerActivity extends NavigationDrawerActivity {

    @Override
    protected NavigationDrawerTopHandler getNavigationDrawerTopHandler() {
        // Return the Top Items of the NavigationDrawer. Can be Sections or Items.
        return new NavigationDrawerTopHandler()
                .addSection(R.string.section1)
                .addItem(R.string.item1, new MyFragment1())
                .addItem(R.string.item2, new MyFragment2())
                .addSection(R.string.section2)
                .addItem(R.string.item3, R.drawable.ic_item3, new MyFragment3())
                .addItem(R.string.item4, R.drawable.ic_item4, new MyFragment4());
    }

    @Override
    protected NavigationDrawerBottomHandler getNavigationDrawerBottomHandler() {
        // Return the Bottom Items of the NavigationDrawer. Can be Settings, HelpAndFeedback or Items.
        return new NavigationDrawerBottomHandler()
                .addSettings(new View.OnClickListener() {

                    @Override
                    public void onClick(View v) {
                        // TODO: write your code here: e.g. start your own Settings Activity
                    }

                })
                .addHelpAndFeedback(new View.OnClickListener() {

                    @Override
                    public void onClick(View v) {
                        // TODO: write your code here: e.g. start your own HelpAndFeedback Activity
                    }

                });
    }

    @Override
    protected int defaultNavigationDrawerItemSelectedPosition() {
        // Return the position of the default selected item.
        return 1;
    }

}
```

### 4. ViewPagerActivity
*Your Activity will contain a ViewPager (with or not the indicator).*  
#### Functionalities  
* Material Design with API >= 9  
* Easily to add Pages
* ViewPager Indicator implemented
* No need layout (only Pages Layouts)  

#### Code
```java
import com.blunderer.materialdesignlibrary.activities.ViewPagerActivity;

public class MyViewPagerActivity extends ViewPagerActivity {

    @Override
    protected ViewPagerHandler getViewPagerHandler() {
        // Return the Pages of the ViewPager.
        return new ViewPagerHandler()
                .addPage(R.string.section1, new MyFragment1())
                .addPage(R.string.section2, new MyFragment2());
    }

    @Override
    protected boolean showViewPagerIndicator() {
        // If return true, the ViewPager Indicator will be shown.
        return true;
    }

    @Override
    protected boolean replaceActionBarTitleByViewPagerItemTitle() {
        // If return true, the ActionBar Title will be replaced by Pages Titles.
        return true;
    }

    @Override
    protected int defaultViewPagerItemSelectedPosition() {
        // Return the position of the default selected page.
        return 0;
    }

}
```

### 5. ViewPagerWithTabsActivity
*Your Activity will contain a ViewPager with tabs.*  
#### Functionalities  
* Material Design with API >= 9  
* Easily to add Pages
* ViewPager with Tabs implemented
* No need layout (only Pages Layouts)  

#### Code
```java
import com.blunderer.materialdesignlibrary.activities.ViewPagerWithTabsActivity;

public class MyViewPagerActivity extends ViewPagerWithTabsActivity{

    @Override
    protected ViewPagerHandler getViewPagerHandler() {
        // Return the Pages of the ViewPager.
        return new ViewPagerHandler()
                .addPage(R.string.section1, new MyFragment1())
                .addPage(R.string.section2, new MyFragment2());
    }

    @Override
    protected int defaultViewPagerItemSelectedPosition() {
        // Return the position of the default selected page.
        return 0;
    }

}
```