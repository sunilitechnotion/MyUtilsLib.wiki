Welcome to the MyUtilsLib wiki!

**1. SharedPreferences can be access using MyPreferences**
**2. Common functions can be access using MyAppUtils**

**3. Recyclerview Adapter **
 
**How to Use:**
Create your ViewHolder class & extend GenericViewHolder

`public class YourViewHolder extends GenericViewHolder {`
    `private YourModel mItem;`
    `public YourViewHolder(final View itemView) {`
        `super(itemView);`
    `}`

    `public void bindData(final Object element) {`
        `mItem = (YourModel) element;`
        `// set whatever you want. for instance;`
        `name.setText(mItem.getName());`
    `}`
`}`

In your activity/fragment class you can initialize adapter like below;

`GenericRecyclerAdapter mAdapter;
RecyclerView rvList;`

` rvList.setLayoutManager(new LinearLayoutManager(this)); //set your layout manager
    mAdapter = new GenericAdapterBuilder()
                .addModel(
    		        R.layout.contact_row, //set your row's layout file
                        YourViewHolder.class, //set your view holder class
                        YourModel.class) // set your model class(If you use just String list, it can be just String.class)
                .execute();
    rvList.setAdapter(mAdapter);`

Set your list like this.

`mAdapter.setList(mList);`



