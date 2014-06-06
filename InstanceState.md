`InstanceState` annotation is used to remove ugly saving / restoring state in `Activity` or `Fragment`.

### Usage

Now you can write

```Java
import android.app.Fragment;
import hrisey.InstanceState;
import java.util.ArrayList;

public class MyFragment extends Fragment {

    @InstanceState
    private int myInt;
    @InstanceState
    private MyParcelable myParcelable;
    @InstanceState
    private ArrayList<String> myStrings;

    // ...
}
```

instead of

```Java
import android.app.Fragment;
import android.os.Bundle;
import java.util.ArrayList;

public class MyFragment extends Fragment {

    private static final String MY_INT = "myInt";
    private static final String MY_PARCELABLE = "myParcelable";
    private static final String MY_STRINGS = "myStrings";

    private int myInt;
    private MyParcelable myParcelable;
    private ArrayList<String> myStrings;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        if (savedInstanceState != null) {
            this.myInt = savedInstanceState.getInt(MY_INT);
            this.myParcelable = savedInstanceState.getParcelable(MY_PARCELABLE);
            this.myStrings = savedInstanceState.getStringArrayList(MY_STRINGS);
        }
    }

    @Override
    public void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt(MY_INT, this.myInt);
        outState.putParcelable(MY_PARCELABLE, this.myParcelable);
        outState.putStringArrayList(MY_STRINGS, this.myStrings);
    }

    // ...
}
```

### Details

    // TODO

### Hints

1. Curious about how generated code looks like? Take a look at files starting with InstanceState in [before](https://github.com/mg6maciej/hrisey/tree/develop/test/transform/resource/before) and [after](https://github.com/mg6maciej/hrisey/tree/develop/test/transform/resource/after-delombok).

### Works well with

* fields annotated with @Parcelable
