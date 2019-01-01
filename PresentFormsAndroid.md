> This article will help you to present bold forms and use them.

## Form Events

To controll the form presentation firstly implement the interface `FormProvider`.
##### NOTE: If `FormProvider` won't be implemented, the presented forms would be the BoldAI SDK's defaults

```java
fun presentForm(formData: FormData, formListener: FormListener)
```

`FormData` - contains all the data needed to present the form:

* `fields`: A list of `FormField` objects
* `FormField`: An object that includes data used to create a form field
* `strings`: The brandings map
* `Form`: Includes the form data recieved from the server
* `Context`: The context of the app

`FormListener` - The form completion - to be called when the form is submitted.
```java
formListener.onComplete(formData.form)
```
##### NOTE: If `formData.form` is null the presented forms would be the BoldAI SDK's defaults

`formData.form` - an object that contains the formFields data, this object should be updated according to the the user's input


## Implementation example

### Form Implementation

```kotlin
interface FormPresenter {
    fun build()
    fun submit()
}

class PreChatFormDummy: Fragment(), FormPresenter {

    var listener: WeakReference<FormListener>? = null
    private var formConfiguration: FormConfiguration? = null
    private var isSubmited: Boolean = false
    lateinit var formData: FormData

    companion object {

        @JvmStatic fun  create(formData: FormData, configuration: FormConfiguration = FormConfiguration.FormDefaults(),
                formListener: FormListener? = null): Fragment{

            return PreChatFormDummy().apply {
                formConfiguration = configuration
                listener = formListener?.weakRef()
                this.formData = formData
            }
        }
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
    return inflater.inflate(R.layout.prechat_layout, container, false)
}

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        build()
    }

    override fun build() {
        .....
        update the formData.form with form field listeners
    }

    override fun submit() {
        isSubmited = true
        listener?.get()?.onComplete(formData.form)
        fragmentManager?.popBackStack()
    }

    override fun onStop() {
        super.onStop()

        if(!isSubmited){
            listener?.get()?.onComplete(null)
        }
    }
}
```

### The `FormProvider` interface Implementation
```java
    @Override
    public void presentForm(@Nullable FormData formData, @Nullable FormListener formListener) {

        // Demo implementation - present a dummy form :

         if (formData != null) {
            Fragment fragment = null;
            if (formData instanceof PreChatData) {
                fragment = PreChatFormDummy.create((PreChatData) formData, formListener);
            } else if (formData instanceof PostChatData) {
                .....
            }

            getFragmentManager()
                    .beginTransaction()
                    .add(R.id.content_main, fragment)
                    .addToBackStack(null)
                    .commit();
        }


        Log.d("formData", "form type: " + formData.getFormType() + " form data:" + formData.logFormBrandings());
    }
```