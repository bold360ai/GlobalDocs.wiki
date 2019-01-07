> This article will help you to present bold forms and use them.

## Form Events

The SDK provides some of the Forms implementations. In order to change provided implementation, or add 
implementations that are not available, one need to implement the `FormProvider` interface, and pass it on `ChatController` build.

```kotlin
interface FormProvider {
    fun presentForm(formData: FormData, callback: FormListener)
}

//passing FormProvider
new ChatController.Builder(getContext()).formProvider(FormProviderImpl)...build(...)
```

* `FormData` - contains all the data needed to present the form:
* `fields`: A list of `FormField` objects
* `FormField`: An object that includes data used to create a form field
* `strings`: The brandings map
* `Form`: Includes the form data recieved from the server
* `Context`: The context of the app

* `FormListener` - The form completion block
    *  To be called when the form is submitted:
    ```kotlin
    formListener.onComplete(formData.form)
    ```
    ##### `formData.form` Is the submitted form, will contain the user inputs.

    *  To be called at the form cancelation:
    ```kotlin
    formListener.onCancel(formType)
    ```
    ##### `formType` is the string of one of the constants: PreChatForm / PostChatForm / UnavailabilityForm
##### NOTE: Call completion callback with null to get the SDKs form implementation.

## Implementation example

### Form Implementation

```kotlin
interface FormPresenter {
    fun build()
    fun submit()
}

class PreChatFormDummy: Fragment(), FormPresenter {

    private var data: FormData? = null
    private var isSubmitted = false
    private var listener: WeakReference<FormListener>? = null

    companion object {
        @JvmStatic fun create(data: FormData, listener: FormListener) : Fragment {
            return FormDummy().apply {
                this.data = data
                this.listener = listener.weakRef()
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
        isSubmitted = true
        listener?.get()?.onComplete(data?.chatForm)
        fragmentManager?.popBackStack()
    }

     override fun onStop() {

        if (!isSubmitted) {
            listener?.get()?.onCancel(data?.formType)
        }

        super.onStop()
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
                fragment = FormDummy.create(formData, callback)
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