Welcome to the MyUtilsLib wiki!

**1. SharedPreferences can be access using MyPreferences**

**How to Use:**

1. Initialize SharedPreference

```
MyPreferences myPreferences ;
myPreferences = new MyPreferences(MainActivity.this,"TestLib"); // Second param is Preference Name
or
myPreferences = new MyPreferences(MainActivity.this,"TestLib",0); // Second param is Preference Name, Third param is Preference Mode

```

2. Set Preference

```
myPreferences.setPreference("Test","LibExample"); 
```

3. Get Preference

```
myPreferences.getPreference("Test")
```

**2. Common functions can be access using MyAppUtils**

Example:

```
MyAppUtils.getTodaysDate("dd-mm-yyyy");
```

**3. Recyclerview Adapter**

 
**How to Use:**

1. Create your ViewHolder class & extend GenericViewHolder

```
import android.util.Log;
import android.view.View;
import android.widget.LinearLayout;
import android.widget.TextView;

public class MyViewHolder extends GenericViewHolder {

    private MyBean mItem;

    TextView txtName ;
    LinearLayout llMain ;

    ClickListener clickListener;

    public interface ClickListener{
        void onItemClicked(MyBean item);
    }

    public MyViewHolder(final View itemView, final ClickListener clickListener) {
        super(itemView);
        this.clickListener = clickListener ;

        txtName = itemView.findViewById(R.id.txtName);
        llMain = itemView.findViewById(R.id.llMain);
    }

    public void bindData(final Object element) {
        mItem = (MyBean) element;
        // set whatever you want. for instance;
        txtName.setText(mItem.getName());

        llMain.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                clickListener.onItemClicked(mItem);
            }
        });
    }
}

```
 
2. In your activity/fragment class you can initialize adapter like below;

```
RecyclerView rvList ;
GenericRecyclerAdapter mAdapter;
```

```
mAdapter = new GenericAdapterBuilder()
                .addModel(
                        R.layout.itemview, //set your row's layout file
                        MyViewHolder.class, //set your view holder class
                        MyBean.class) // set your model class(If you use just String list, it can be just String.class)
                .setFilterEnabled() // for filter
                .execute();
```

3. Set your list like this.

```
mAdapter.setList(mList);
```

4. Add search functionality

```
mAdapter.setFilter(new SearchFilter(mAdapter));
```

**Example search filter class;**

```
import android.widget.Filter;
import java.util.ArrayList;

public class SearchFilter extends Filter {

    private GenericRecyclerAdapter mAdapter;

    public SearchFilter(GenericRecyclerAdapter pAdapter) {
        mAdapter = pAdapter;
    }

    @Override
    protected FilterResults performFiltering(CharSequence constraint) {

        FilterResults results = new FilterResults();

        final ArrayList<Object> list = mAdapter.mOriginalObjectList;

        final ArrayList<Object> filteredList = new ArrayList<>();

        String filterableString = "";

        for (Object lModel : list) {
            if (lModel instanceof MyBean) {
                filterableString = ((MyBean) lModel).getName();
            }
            if (filterableString.contains(constraint.toString())) {
                filteredList.add(lModel);
            }
        }

        results.values = filteredList;
        results.count = filteredList.size();

        return results;
    }

    @Override
    protected void publishResults(CharSequence constraint, FilterResults results) {
        mAdapter.mObjectList = (ArrayList<Object>) results.values;
        mAdapter.notifyDataSetChanged();
    }
}
```

