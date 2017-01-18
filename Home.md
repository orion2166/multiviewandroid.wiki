I am here to help with some android development. This blog is mainly to give my version of how to use grid view and how I hope that it helps with others on the development of their own applications. I am willing to accept feedback. I fully know this is probably not the best way to do it as well not the first to post about it but I hope it helps.

For my android versions I will be working with 

Compile Sdk Version - API 24: Android 7.0(Nougat)
Build Tools Version - 24.0.2

I am now going to dive into the code and the files I updated and changed

MainActivity.Java:

```Java
package com.orion2166projects.multiviewandroid;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    topview_activity views; //Initialization of gridview
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        views = (topview_activity)findViewById(R.id.view);  //Instantiation of the view based on the XML Id
        views.setNumColumns(10); //Sets the amount of columns usable
        views.input_values(new String[]{"1","1","1","1"}); // Inputs values which is from an array of strings
    }

}

```

For the main activity which is the context and creation of the first activity brought up on the android phone. Every thing is basic but the main thing is creating the view and instantiating it.

```Java
topview_activity views;
views = (topview_activity)findViewById(R.id.view);
```

After that you can modify the columns and other structures of the Grid view.
```Java
views.setNumColumns(10);
views.input_values(new String[]{"1","1","1","1"}); 
```
