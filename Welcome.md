```
dependencies {
    compile 'com.github.mixey:validator:1.0'
}
```

## Usage 

1) Snippet.xml
``` XML
<android.support.design.widget.TextInputLayout
	android:id="@+id/layout_organization_name"
	android:layout_width="match_parent"
	android:layout_height="wrap_content">

	<EditText
		android:id="@+id/text_organization_name"
		android:layout_width="match_parent"
		android:layout_height="wrap_content"
		android:ems="10"
		android:hint="@string/field_organization_name"
		android:inputType="textPersonName" />
</android.support.design.widget.TextInputLayout>

```
2) Snippet.java
``` Java
class AnyView {
@BindViewValidator(type = ValidatorType.NUMBER, hasLayout = true)
EditText textView;

private IBindValidator bindValidator;

 @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        bindValidator = BindValidator.bind(this);

        // example validator usage 
        ValidatorGroup v = bindValidator.getValidator(); 
        if (!v.validate()) {
            bindValidator.setError(v.getErrors());            
        }
    }
}
```





